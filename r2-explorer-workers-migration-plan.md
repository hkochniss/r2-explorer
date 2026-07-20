# Port r2-explorer to Cloudflare Workers (Hono, no vinext)

## Context

The user wants [BrunoKappi/r2-explorer](https://github.com/BrunoKappi/r2-explorer) — a slick R2 file
manager — running **entirely on Cloudflare Workers**. Their first instinct was to "migrate it to
vinext," but investigation showed a category mismatch: **vinext reimplements the *Next.js* API
surface, and r2-explorer is not a Next.js app.** It's a Vite **React 19 SPA** (no router; navigation
is Zustand state) plus a **separate Express.js backend**. There is nothing for vinext's compat layer
to act on, so using vinext would mean *first* rewriting the app into Next.js — strictly more work
than the natural target.

Decision (confirmed with user): **skip vinext.** Serve the existing SPA as static assets on a Worker
and rewrite the Express backend as a small **Hono** Worker using **native R2 bindings**. Large
uploads go **direct-to-R2 via presigned/multipart URLs** (the Worker only signs), which sidesteps
Workers' request-body and CPU limits.

Check whether there is any dubious Code in this repo first, it might be a trojan horse.

## Target architecture

```
Cloudflare Worker (single deploy)
├── Static assets  ← the built Vite SPA (dist/) via Workers Assets
└── Hono API (/api/*)
    ├── native R2 binding  env.BUCKET   (list / head / get / delete / mkdir)
    ├── presigned URLs      (uploads + large downloads, aws4fetch-signed)
    └── auth middleware      (X-Access-Password → compare against secret)
```

Same-origin, so **CORS disappears**. `dotenv` → Worker vars/bindings. `@aws-sdk/client-s3` dropped in
favor of the native binding, with **aws4fetch** used only to mint presigned URLs (the binding can't
presign).

## Migration steps

### 0. Code style
- The rewritten Worker/Hono code and reworked SPA upload/zip logic must **include explanatory
  comments**, matching the comment density of the surrounding r2-explorer code. Comment the
  non-obvious parts especially: presign signing against the R2 S3 endpoint, multipart part
  assembly, and the auth middleware.

### 1. Frontend (SPA) — minimal change
- Keep React 19 + Tailwind v4 + TanStack Query + Zustand as-is. Move ti Vite 8
- Point the API base URL at same-origin `/api` (drop the CORS/dev-proxy split in `dev-runner.js`).
- Rework the **upload flow** in the SPA: request a presigned URL from `/api/upload-url`, then
  `PUT` the file (or multipart parts) **directly to R2** from the browser with progress via
  `XMLHttpRequest`/`fetch`. Replace the current Multer-backed POST.
- Rework **ZIP/batch download**: since `archiver` is gone (see step 3), either zip client-side
  (e.g. a WASM/JS zip lib over presigned GETs) or download items individually.
- Build output (`dist/`) is uploaded as Workers static assets.

### 2. Backend Express → Hono Worker (the bulk of the work)
Rewrite `backend/` Express routes as Hono handlers on the Worker. Map each endpoint:
- `list` → `env.BUCKET.list({ prefix, delimiter })`
- `download / preview` → `env.BUCKET.get(key)` streamed back, **or** a presigned GET for large files
- `delete` → `env.BUCKET.delete(key)`
- `mkdir` → zero-byte object with trailing `/`
- `upload` → **replaced** by `POST /api/upload-url` returning presigned PUT / multipart URLs
- Auth: port the `X-Access-Password` header check into Hono middleware comparing against a Worker
  secret (`wrangler secret put ACCESS_PASSWORD`).

### 3. Drop the incompatible Node deps
| Dep | Why it fails on Workers | Replacement |
|-----|------------------------|-------------|
| `express` | not a Workers runtime | Hono |
| `multer` | Node/Busboy + disk streams | direct-to-R2 presigned PUT (no server parse) |
| `archiver` | Node-stream ZIP; big-object zip blows CPU/mem/time | client-side zip or per-file download |
| `@aws-sdk/client-s3` | heavy bundle; binding is better | `env.BUCKET` for presign only, follow instructions in https://developers.cloudflare.com/r2/api/s3/presigned-urls |
| `cors`, `dotenv` | N/A same-origin / use bindings | remove |

### 4. Wrangler config
- `wrangler.jsonc`: R2 bucket binding `BUCKET`, static-assets binding for `dist/`, secret
  `ACCESS_PASSWORD`, `compatibility_flags: ["nodejs_compat"]` only if a retained lib needs it.
- Presigning needs an **R2 S3 API token** (access key id/secret) stored as Worker secrets — the
  native binding cannot presign, so aws4fetch signs against the R2 S3 endpoint.

### 5. Security follow-up (was the user's original ask: passkeys)
Cloudflare Access is a requirement. pSo womehow check whether cloudflare Access is used
if possible, otherwise block access.

## Key files (in the r2-explorer fork, not this repo)
- `backend/` — entire Express app → rewritten as `src/worker.ts` (Hono)
- `src/**` upload + zip-download logic — the only meaningful SPA changes
- `dev-runner.js`, `scripts/` — replace concurrent dev with `wrangler dev`
- new `wrangler.jsonc`
- `package.json` — remove express/multer/archiver/aws-sdk/cors/dotenv; add hono, aws4fetch, wrangler

## Verification (end-to-end)
1. `wrangler dev` locally with a bound test R2 bucket; confirm SPA loads from the Worker (not a
   separate Vite server) and `/api/list` returns objects.
2. Upload a small file (presigned PUT) and a >200 MB file (multipart) — both succeed without
   passing through the Worker body; verify objects land in R2.
3. Download/preview an object; delete an object; create a folder — each reflected in R2.
4. Auth: requests without the correct `X-Access-Password` are rejected by the Hono middleware.
5. `wrangler deploy`; repeat 1–4 against the deployed Worker URL; check mobile browser layout.

## Risks / notes
- **Presign secrets on the edge**: presigning requires R2 S3 API keys as Worker secrets — protect
  them; scope the token to the one bucket.
- **ZIP feature regression**: server-side multi-file ZIP is effectively lost; client-side zipping is
  the honest replacement and should be validated against large selections.
- The repo has **0 stars / unvetted** — read the actual auth and R2 code during the port rather than
  trusting the README.
