# `convex-azure-blob-storage` Guide for LLMs & Coding Agents

Use this guide when generating or modifying code that consumes
`convex-azure-blob-storage` in a Convex application. Every snippet uses exact
APIs exported by `convex-azure-blob-storage@0.2.0`.

---

## Decision Matrix

- **Single-PUT vs. Resumable Block Uploads:**
  - Use default single-PUT (`blockUploads: false`) for typical files (images,
    PDFs, up to your `maxBytes`; default 10 MiB). Supports `md5` checksums and
    `requireMalwareScan`.
  - Opt into `blockUploads: true` for large files that need chunked uploads and
    in-memory `pause()` / `resume()`. Requires passing `size` to
    `generateUploadUrl` and exporting `renewUploadUrl`. Confirmed reads are
    served from an immutable snapshot. Cannot be combined with `md5` or
    `requireMalwareScan`.
- **Shared Account Key vs. Microsoft Entra:**
  - Set `AZURE_BLOB_KEY` for simplest setup (works with Azurite locally).
  - Leave `AZURE_BLOB_KEY` unset and set `AZURE_BLOB_TENANT_ID`,
    `AZURE_BLOB_CLIENT_ID`, and `AZURE_BLOB_CLIENT_SECRET` when the storage
    account disables shared key access. Requires an hourly
    `refreshUserDelegationKey` cron and passing `ctx` to `urlForFile()`.
- **Browser `confirmUpload` vs. Event Grid:**
  - Browser confirmation (`useUploadFile` calling `confirmUpload`) is the
    default.
  - Add `azure.eventGridHandler({ secret, onUpload })` in `convex/http.ts` if
    uploads must still confirm when the browser tab closes mid-flow.
- **Direct Browser Upload vs. Server-Side Store:**
  - Use `clientApi()` + `useUploadFile()` (or `uploadToAzure()`) for user
    uploads so file bytes never pass through Convex.
  - Use `azure.store()` (bytes already in an action) or `azure.storeFromUrl()`
    (Azure copies directly from an HTTPS URL, up to 5000 MiB) for server-side
    ingestion.
- **Signed Read URLs vs. Public/CDN Base URL:**
  - Leave `AZURE_BLOB_PUBLIC_BASE_URL` unset for private containers (default):
    `getUrl()` returns a time-windowed read-only SAS URL.
  - Set `AZURE_BLOB_PUBLIC_BASE_URL` for a CDN or public-read container.
    Snapshot-backed block uploads still use signed snapshot URLs so the mutable
    base blob is never served.

---

## Copy-Pasteable Patterns

### 1. Wire Component in `convex/convex.config.ts`

```ts
import { defineApp } from "convex/server";
import azureBlobStorage from "convex-azure-blob-storage/convex.config.js";

const app = defineApp();
app.use(azureBlobStorage);

export default app;
```

### 2. Configure Client, Upload API, and Maintenance Actions (`convex/files.ts`)

```ts
import { AzureBlob, IMAGE_CONTENT_TYPES } from "convex-azure-blob-storage";
import { v } from "convex/values";
import { components, internal } from "./_generated/api";
import { internalAction, internalMutation } from "./_generated/server";

export const azure = new AzureBlob(components.azureBlobStorage, {
  maxBytes: 5 * 1024 * 1024, // default 10 MiB
  allowedContentTypes: {
    ...IMAGE_CONTENT_TYPES,
    "application/pdf": "pdf",
  },
});

// Explicit annotation prevents TS7022 circular inference when onUpload references this module.
const uploadApi: ReturnType<AzureBlob["clientApi"]> = azure.clientApi({
  identify: async (ctx) => (await ctx.auth.getUserIdentity())?.subject ?? null,
  checkUpload: async (_ctx, { size }) => {
    if (size !== undefined && size > 5 * 1024 * 1024) {
      throw new Error("File exceeds quota");
    }
  },
  onUpload: internal.files.onFileReady,
});

export const { generateUploadUrl, renewUploadUrl, confirmUpload, scanMalware } =
  uploadApi;

export const onFileReady = internalMutation({
  args: { fileId: v.string() },
  returns: v.null(),
  handler: async (ctx, { fileId }) => {
    const file = await azure.getFile(ctx, fileId);
    if (!file) return null;
    // Update your app tables atomically with the file becoming ready.
    // Do NOT perform network calls here; schedule an action if needed.
    return null;
  },
});

export const purge = internalAction({
  args: { fileId: v.string() },
  returns: v.boolean(),
  handler: async (ctx, { fileId }) => await azure.purge(ctx, fileId),
});

export const sweep = internalAction({
  args: { run: v.optional(v.number()) },
  returns: v.number(),
  handler: async (ctx, args): Promise<number> =>
    await azure.sweep(ctx, {
      continueWith: internal.files.sweep,
      run: args.run,
    }),
});

// Required only in Microsoft Entra mode (run once after deploy as well).
export const refreshUserDelegationKey = internalAction({
  args: {},
  returns: v.null(),
  handler: async (ctx) => {
    await azure.refreshUserDelegationKey(ctx);
    return null;
  },
});
```

### 3. Required Crons (`convex/crons.ts`)

```ts
import { cronJobs } from "convex/server";
import { internal } from "./_generated/api";

const crons = cronJobs();

// Always required: cleans up abandoned pending uploads and retries failed deletes.
crons.hourly("sweep azure blobs", { minuteUTC: 17 }, internal.files.sweep, {});

// Microsoft Entra mode only (hourly, not daily).
crons.interval(
  "refresh Azure Blob user delegation key",
  { hours: 1 },
  internal.files.refreshUserDelegationKey,
  {},
);

// Only when requireMalwareScan: true.
crons.interval(
  "check malware scan results",
  { minutes: 1 },
  internal.files.scanMalware,
  {},
);

export default crons;
```

### 4. Serving, Listing, Updating, and Deleting Files

```ts
import { paginationOptsValidator } from "convex/server";
import { ConvexError, v } from "convex/values";
import { internal } from "./_generated/api";
import { mutation, query } from "./_generated/server";
import { azure } from "./files";

export const listMyFiles = query({
  args: { paginationOpts: paginationOptsValidator },
  handler: async (ctx, { paginationOpts }) => {
    const userId = (await ctx.auth.getUserIdentity())?.subject;
    if (!userId) throw new ConvexError("Unauthorized");
    const page = await azure.list(ctx, { uploadedBy: userId, paginationOpts });
    return {
      ...page,
      page: await Promise.all(
        page.page.map(async (file) => ({
          ...file,
          // Pass ctx so Entra mode can read the cached delegation key.
          url: await azure.urlForFile(file, {}, ctx),
          downloadUrl: await azure.urlForFile(file, { download: true }, ctx),
        })),
      ),
    };
  },
});

export const renameFile = mutation({
  args: { fileId: v.string(), fileName: v.string() },
  returns: v.boolean(),
  handler: async (ctx, { fileId, fileName }) => {
    const userId = (await ctx.auth.getUserIdentity())?.subject;
    const file = await azure.getFile(ctx, fileId);
    if (!userId || !file || file.uploadedBy !== userId) {
      throw new ConvexError("Unauthorized");
    }
    return await azure.updateFile(ctx, fileId, { fileName });
  },
});

export const deleteFile = mutation({
  args: { fileId: v.string() },
  returns: v.boolean(),
  handler: async (ctx, { fileId }) => {
    const userId = (await ctx.auth.getUserIdentity())?.subject;
    const file = await azure.getFile(ctx, fileId);
    if (!userId || !file || file.uploadedBy !== userId) {
      throw new ConvexError("Unauthorized");
    }
    // Stops getUrl() from serving the file atomically in this mutation.
    const marked = await azure.markForDeletion(ctx, fileId);
    if (marked) {
      await ctx.scheduler.runAfter(0, internal.files.purge, { fileId });
    }
    return marked;
  },
});
```

### 5. Frontend Uploads (React & Vanilla JS)

**React (`convex-azure-blob-storage/react`):**

```tsx
import { useUploadFile } from "convex-azure-blob-storage/react";
import { api } from "../convex/_generated/api";

function Uploader() {
  const {
    upload,
    pause,
    resume,
    cancel,
    canResume,
    progress,
    isUploading,
    error,
  } = useUploadFile(api.files);

  return (
    <div>
      <input
        type="file"
        disabled={isUploading}
        onChange={async (e) => {
          const file = e.target.files?.[0];
          if (!file) return;
          try {
            const fileId = await upload(file);
            console.log("Uploaded:", fileId);
          } catch {
            // error state is already populated; handle rejection here
          }
        }}
      />
      {isUploading && <progress value={progress ?? 0} max={1} />}
      {isUploading && <button onClick={pause}>Pause</button>}
      {canResume && <button onClick={() => void resume()}>Resume</button>}
      {(isUploading || canResume) && <button onClick={cancel}>Cancel</button>}
      {error && <p>{error.message}</p>}
    </div>
  );
}
```

**Vanilla JS (without React):**

```ts
import { uploadToAzure } from "convex-azure-blob-storage/react";

// 1. Call your generateUploadUrl mutation -> ticket
// 2. PUT the bytes directly to Azure with ticket.headers
await uploadToAzure(ticket.uploadUrl, file, {
  headers: ticket.headers,
  onProgress: (fraction) => console.log(Math.round(fraction * 100)),
});
// 3. Call your confirmUpload action with { fileId: ticket.fileId }
```

### 6. Server-Side Ingestion (`store`, `storeFromUrl`) & Reading (`read`)

```ts
import { v } from "convex/values";
import { internalAction } from "./_generated/server";
import { azure } from "./files";

export const importFromUrl = internalAction({
  args: { sourceUrl: v.string(), uploadedBy: v.string() },
  handler: async (ctx, { sourceUrl, uploadedBy }) => {
    const result = await azure.storeFromUrl(ctx, {
      sourceUrl,
      contentType: "image/png",
      uploadedBy,
      tags: { source: "import" },
    });
    if (!result.ok) throw new Error(result.reason);
    return result.fileId;
  },
});

export const readFirstKilobyte = internalAction({
  args: { fileId: v.string() },
  handler: async (ctx, { fileId }) => {
    const res = await azure.read(ctx, fileId, {
      range: { start: 0, end: 1023 },
    });
    if (!res) return null;
    return await res.arrayBuffer();
  },
});
```

### 7. Event Grid Confirmation (`convex/http.ts`)

```ts
import { httpRouter } from "convex/server";
import { internal } from "./_generated/api";
import { azure } from "./files";

const http = httpRouter();

http.route({
  path: "/azure-blob/events",
  method: "POST",
  handler: azure.eventGridHandler({
    secret: process.env.AZURE_BLOB_EVENT_GRID_SECRET ?? "", // >= 32 chars
    onUpload: internal.files.onFileReady,
  }),
});

export default http;
```

### 8. Offline Testing with `convex-test`

```ts
import azureBlobTest from "convex-azure-blob-storage/test";
import { convexTest } from "convex-test";
import { vi } from "vitest";
import schema from "./schema";

const modules = import.meta.glob("./**/*.ts");

function initTest() {
  const t = convexTest(schema, modules);
  azureBlobTest.register(t); // pass custom name if mounted under another name
  return t;
}

// Stub global fetch for Azure HEAD/GET/PUT/DELETE requests in unit tests:
vi.stubGlobal("fetch", async (input: RequestInfo | URL, init?: RequestInit) => {
  // Return mock Azure responses matching method/URL
  return new Response(null, { status: 200 });
});
```

---

## Common Pitfalls to Avoid

1. **Forgetting to authorize app functions:** `azure.getFile`, `azure.getUrl`,
   `azure.list`, `azure.updateFile`, `azure.read`, `azure.markForDeletion`,
   `azure.purge`, `azure.getTags`, `azure.setTags`, and tier methods do **not**
   check `ctx.auth`. Always verify the caller in your public
   queries/mutations/actions.
2. **Omitting `ctx` in `urlForFile(file, options, ctx)` under Entra:** Works
   with shared key, throws under Entra because `urlForFile` needs `ctx` to read
   the cached user delegation key from the component table.
3. **Forgetting the `refreshUserDelegationKey` cron (or initial run) in Entra
   mode:** Delegation keys last 24 hours; schedule the cron **hourly** (not
   daily) and run it once right after deploy so the cache is warm before the
   first upload.
4. **Combining incompatible options:** `requireMalwareScan: true` +
   `blockUploads: true` throws at construction. Passing `md5` with
   `blockUploads: true` throws a `ConvexError`.
5. **TS7022 circular inference with `onUpload`:** If `onUpload` points to an
   `internalMutation` in the same file as `azure.clientApi(...)`, type the
   intermediate variable as
   `const uploadApi: ReturnType<AzureBlob["clientApi"]> = azure.clientApi(...)`
   before destructuring.
6. **Passing `AZURE_BLOB_KEY` alongside Entra env vars:** If `AZURE_BLOB_KEY` is
   set, shared-key auth wins silently and Entra credentials are ignored.
7. **Using `updateFile` to change blob index tags:** `updateFile` is a mutation
   and only updates `fileName` and `metadata`. Use the `setTags` action for
   Azure blob index tags (and remember Entra requires `blobs/tags/read` and
   `blobs/tags/write`, e.g., **Storage Blob Data Owner**, not Contributor).
8. **Missing CORS headers on Azure:** Browser uploads fail with a network/CORS
   error unless the storage account's Blob service CORS rule allows `PUT`,
   `GET`, `HEAD`, `OPTIONS`, the required headers (`content-type`,
   `x-ms-blob-type`, and `content-md5` if using MD5), and exposes `etag`. Run
   `azure.checkSetup(ctx, { origin: "https://your-app.example" })` to verify.
9. **Using one `useUploadFile` hook for concurrent uploads:** Calling `upload()`
   cancels any active upload on that hook instance. Use separate hook instances
   or await uploads sequentially.
10. **Calling `delete` / `purge` directly from a mutation:** `purge` / `delete`
    are actions (they call Azure). In mutations, call
    `azure.markForDeletion(ctx, fileId)` and schedule an `internalAction` that
    calls `azure.purge(ctx, fileId)`.
