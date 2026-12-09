# File transfer: export, import, print

Engineering for files in and out of a slice. UX criteria: `@dx-ui` [export-import-print](../../dx-ui/references/export-import-print.md). MIME/size/scan and presigned URLs: `@fe-security` [uploads-and-downloads](../../fe-security/references/uploads-and-downloads.md). Apply its [CSV formula safety](../../fe-security/references/uploads-and-downloads.md#csv-formula-safety) rules to both exports and import error reports. Worked example: [async-export-job](examples/async-export-job.md).

## Where code lives

| Concern | Layer | Files |
| ------- | ----- | ----- |
| Create job, get status, download call, upload, DTO map | `api/` | `exportApi.ts`, `importApi.ts` |
| Job/upload hooks, polling, cancel, invalidation | `data/` | `exportJob.ts`, `useImportCommit.ts` |
| Scope rules, limits, status enum, error-row types | `domain/` | `exportScope.ts`, `importResult.ts` |
| Dialog/drawer, scope picker, progress, result | `ui/` | `ExportDialog.tsx`, `ImportDrawer.tsx` |

`api/` never touches the DOM. The browser save step (anchor + object URL) is a small `ui/` helper or a module-level `saveBlob`, not part of `api/`.

## Export

### Request

- Build the export body from the **validated `*ListSearch`** used by the list, mapped by the same `toQuery()` ([list-conventions](../../fe-api-contract/references/list-conventions.md)). One mapper, so the file matches the screen.
- Scope is a discriminated union in `domain/`: `{ kind: 'selected', ids }` | `{ kind: 'page', search }` | `{ kind: 'matching', search }`. "All matching" sends the filter plus exclusions, not an id list ([large-tables-and-forms](../../fe-performance/references/large-tables-and-forms.md)).
- Columns and format come from allowlists in `domain/`. Locale and display zone are sent as parameters; do not format in the browser.
- Export data comes from the **API, not the DOM or the loaded page**. A virtualized table holds a window, not the dataset.

### Sync vs async

| Condition (threshold from binding) | Path |
| ---------------------------------- | ---- |
| Row estimate under limit, response in seconds | **Sync blob**: POST/GET, `response.blob()`, save |
| Over limit, or server says so (`202` + job) | **Async job**: create, poll or SSE, then download URL |
| Very large, server-built | Async only. Browser never assembles the file |

Let the server choose: the export endpoint may return the file or `202` with a job id. FE handles both.

### Sync blob download

```ts
export function saveBlob(blob: Blob, filename: string) {
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = filename;
  document.body.append(a);
  a.click();
  a.remove();
  setTimeout(() => URL.revokeObjectURL(url), 0);
}
```

- Always revoke the object URL. It lives until revoked or unload ([MDN createObjectURL](https://developer.mozilla.org/en-US/docs/Web/API/URL/createObjectURL_static)).
- `<a download>` is honored only for same-origin URLs, same-origin `blob:` and `data:`. Cross-origin links navigate instead ([MDN a](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a)). Fetch cross-origin files through the API or use a server `Content-Disposition: attachment`.
- A blob sits in memory. Keep sync blobs small. Past the limit, use a job.

### Filename

- Read it from `Content-Disposition` (`filename*` wins over `filename`, [MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Disposition)). Cross-origin API: the server must expose it via `Access-Control-Expose-Headers`, or the browser hides it.
- Fallback: `<entity>-<yyyy-mm-dd>.<ext>` built in `domain/`. Sanitize server and fallback names per [uploads-and-downloads](../../fe-security/references/uploads-and-downloads.md). `download` converts `/` and `\` to `_`.

### Async job

```text
POST /exports  ->  202 { jobId }   (idempotency key, see below)
poll/SSE  GET /exports/{jobId}  ->  queued | running(progress) | done(downloadUrl, expiresAt) | failed(problem) | canceled
done  ->  download URL (presigned or API) via anchor navigation, not fetch-then-blob
```

- Status transport and stop rule: `@fe-data-sync` [polling-and-realtime](../../fe-data-sync/references/polling-and-realtime.md). `refetchInterval` returns `false` on terminal states. Job id lives in the URL or a downloads-center list, so reload resumes.
- Large files: **download by navigation** to a server URL with `Content-Disposition: attachment`. The browser streams to disk. Do not `fetch().blob()` a large body. Streaming a `ReadableStream` into `showSaveFilePicker` is Chromium-first and secure-context only, so it is an enhancement behind detection, never the only path ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Window/showSaveFilePicker)).
- Presigned URL expiry: fetch a fresh `downloadUrl` on click, not at job completion.
- Cancel: `DELETE /exports/{jobId}` or `POST .../cancel`; abort the poll with the query's `AbortSignal`. Sync requests use `AbortController` and ignore the result.
- Unmount does not cancel the server job. Cancel only on explicit user action.

### Errors

Map through the shared transport mapper (`@fe-errors`, [errors-and-problem-details](../../fe-api-contract/references/errors-and-problem-details.md)).

| Case | Handling |
| ---- | -------- |
| `413`/`422` scope too large or invalid | Message from problem `detail`; keep scope picked |
| `403` | Permission UX, no retry |
| `5xx` or job `failed` | Retry action; reuse the same idempotency key only for a network retry, new key for a user retry |
| `410`/expired URL | Offer "Request again" |

## Import

### Client pre-checks (UX only)

Size, extension, non-empty file, and header-row presence (read the first KB) give fast feedback. **The server is the truth.** Never skip server validation or mirror business rules in the browser. Limits come from binding and must match the server.

### Preview: server vs client parse

| Approach | Use when |
| -------- | -------- |
| **Preview endpoint** (upload, get row-level validation, no commit) | Default. Rules live in one place |
| Client parse for preview | Only for header detection/column mapping on small files. Never decides validity |

Flow: `POST /imports` (upload, returns `importId` + validation summary) -> user confirms -> `POST /imports/{id}/commit` -> poll status -> result with error-report URL.

### Upload mechanics

- Progress: `fetch` has no upload progress. Use `XMLHttpRequest.upload.onprogress` or a client library that wraps it, or report server-side processing progress only.
- Chunked or resumable: only if the binding provides a protocol (tus, multipart-presigned). Otherwise single request with a size cap.
- Presigned storage uploads need the CSP `connect-src` entry (security doc).
- Abort with `AbortController`; the picker keeps the `File` so retry does not re-pick.

### Session expiry during a long upload

A `401` mid-upload follows the `@fe-session` [401 retry rules](../../fe-session/references/session-expiry-and-reauth.md#retry-rules). After interactive re-auth, offer **Resume** or **Restart** per the bound protocol; send nothing until the user acts. Keep the `File` in memory only for the verified original user and scope. Do not persist file bytes. Refresh the token before starting a known-long upload.

### Idempotent commit

- Commit sends an idempotency key tied to `importId` (header name from binding, shared with `@fe-data-sync`). A double click or retry returns the same result, never a second import.
- Disable confirm while pending. Mutation retry stays `off` unless the key is bound.

## Print

- Render print views from **state/API data**, not screenshots, `html2canvas`, or the DOM of a virtualized table. Off-screen rows do not exist in the DOM.
- Use `@media print` CSS and `break-inside: avoid` for rows and signature blocks ([MDN break-inside](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/break-inside)). A dedicated print route can fetch the full dataset and call `window.print()` after data and fonts settle.
- Legal, financial or numbered documents: **server-generated PDF**, downloaded like an export. Browser print is not a controlled artifact.

## Testing

| Layer | Approach |
| ----- | -------- |
| Job lifecycle | MSW handlers return `queued -> running -> done` across polls; assert hook states and that polling stops. Also `failed`, `canceled`, expired URL |
| Polling | Fake timers; advance by the binding interval; assert no poll after terminal and after unmount |
| Sync download | Spy `URL.createObjectURL` / `revokeObjectURL`; assert revoke runs and filename comes from the header |
| Scope | Unit-test `domain/exportScope` -> request body, including exclusions |
| Import | MSW preview with row errors; commit twice with one key returns one result; `401` mid-upload sends no data after interactive re-auth until the user resumes or restarts |
| CSV | Verify actual export and import error-report files per [CSV formula safety](../../fe-security/references/uploads-and-downloads.md#csv-formula-safety) |
| A11y | Progress and result announced via a live region ([wcag-22-and-aria-patterns](../../dx-ui/references/wcag-22-and-aria-patterns.md)) |

## Binding fields

Export threshold, import size/type limits, partial-success policy, downloads-center path, PDF service. See the [file-transfer binding](../../fe-kit/references/repo-binding-template.md#file-transfer-fe-architecture). Reference the idempotency header from [Data sync](../../fe-kit/references/repo-binding-template.md#data-sync-fe-data-sync).

## Anti-patterns

| Avoid | Prefer |
| ----- | ------ |
| Building a huge CSV in the browser from loaded rows | Server export from the same filters |
| Export reads the table DOM | Export reads API data |
| Forgetting `revokeObjectURL` | Revoke after click |
| Poll forever | Stop on terminal state, back off on errors |
| Client-only import validation | Server preview endpoint |
| Commit without an idempotency key | Key per import |
| Screenshot printing | Print from data, server PDF for official files |
