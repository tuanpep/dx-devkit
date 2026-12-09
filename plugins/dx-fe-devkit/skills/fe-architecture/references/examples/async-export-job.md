# Worked example: async export job

Feature slice `orders`. Export all orders matching the list filters as CSV. Over the binding threshold the server answers `202` with a job. Rules: [file-transfer](../file-transfer.md). UX: `@dx-ui` [export-import-print](../../../dx-ui/references/export-import-print.md).

## Layout

```text
features/orders/
  api/exportApi.ts
  data/exportJob.ts
  domain/exportScope.ts
  ui/ExportDialog.tsx
```

## `domain/exportScope.ts`

```ts
import type { OrderListSearch } from './orderListSearch';

export type ExportScope =
  | { kind: 'selected'; ids: string[] }
  | { kind: 'page'; search: OrderListSearch }
  | { kind: 'matching'; search: OrderListSearch; excludeIds: string[] };

export type ExportJobStatus =
  | { state: 'queued' }
  | { state: 'running'; progress: number }
  | { state: 'done'; downloadUrl: string; expiresAt: string }
  | { state: 'failed'; message: string }
  | { state: 'canceled' };

export const isTerminal = (s: ExportJobStatus) =>
  s.state === 'done' || s.state === 'failed' || s.state === 'canceled';
```

## `api/exportApi.ts`

```ts
import { toQuery } from './orderListQuery'; // same mapper as the list

export type ExportStarted =
  | { mode: 'file'; blob: Blob; filename: string }
  | { mode: 'job'; jobId: string };

export async function startExport(scope: ExportScope, key: string, signal?: AbortSignal): Promise<ExportStarted> {
  const res = await http.post('/orders/export', toExportBody(scope, toQuery), {
    headers: { 'Idempotency-Key': key },
    responseType: 'blob',
    signal,
  });
  if (res.status === 202) return { mode: 'job', jobId: await readJobId(res.data) };
  return { mode: 'file', blob: res.data, filename: filenameFrom(res.headers['content-disposition']) };
}

export const getExportJob = (id: string, signal?: AbortSignal) =>
  http.get<ExportJobStatus>(`/orders/export/${id}`, { signal }).then((r) => r.data);

export const cancelExport = (id: string) => http.post(`/orders/export/${id}/cancel`);
```

Header and path names come from the binding. `toExportBody` and `filenameFrom` are small pure helpers (the second falls back to a sanitized default).

## `data/exportJob.ts`

```ts
export const exportKeys = { job: (id: string) => ['orders', 'export', id] as const };

export function useExportJob(jobId: string | undefined) {
  return useQuery({
    queryKey: exportKeys.job(jobId ?? 'none'),
    queryFn: ({ signal }) => getExportJob(jobId!, signal),
    enabled: !!jobId,
    refetchInterval: (q) => (q.state.data && isTerminal(q.state.data) ? false : POLL_MS),
  });
}

export function useStartExport() {
  const key = useRef(crypto.randomUUID()); // new key per user attempt
  return useMutation({
    mutationFn: (scope: ExportScope) => startExport(scope, key.current),
    onSuccess: (r) => { if (r.mode === 'file') saveBlob(r.blob, r.filename); },
    onSettled: () => { key.current = crypto.randomUUID(); },
  });
}
```

`POLL_MS` is the binding polling default. The job id also goes into the URL or the downloads-center list so a reload resumes.

## `ui/ExportDialog.tsx` (behavior only)

1. Scope picker shows the three scopes with counts. "Matching" lists active filters in words.
2. Zero matches: confirm disabled with "Nothing to export for these filters."
3. Confirm -> `useStartExport`. `file` mode downloads and closes. `job` mode closes and adds a row to the downloads center.
4. Downloads-center row uses `useExportJob`. On `done`, the button navigates to `downloadUrl` (fresh URL fetched on click). On `failed`, "Try again" starts a new key.
5. Cancel calls `cancelExport` and the row shows `canceled`.

## Test sketch

```ts
server.use(
  http.post('/orders/export', () => new HttpResponse(JSON.stringify({ jobId: 'j1' }), { status: 202 })),
  http.get('/orders/export/j1', pollSequence([
    { state: 'queued' }, { state: 'running', progress: 60 },
    { state: 'done', downloadUrl: '/files/j1.csv', expiresAt: '2026-12-10T00:00:00Z' },
  ])),
);
vi.useFakeTimers();
// start export, advance POLL_MS x3, expect state 'done', then advance again and expect no further GET /orders/export/j1
```

Also cover: `failed`, `canceled`, sync `file` mode revokes the object URL, and the same idempotency key on a network retry.
