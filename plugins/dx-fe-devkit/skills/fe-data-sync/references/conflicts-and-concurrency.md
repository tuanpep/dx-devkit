# Conflicts and concurrency

Goal: a stale write never silently replaces newer server data.

## Version token

Take the mechanism from the binding. Do not invent one the API lacks.

| Mechanism | Client does | Conflict signal |
| --------- | ----------- | --------------- |
| ETag + `If-Match` | Store `ETag` from GET, send `If-Match` on PUT/PATCH/DELETE | `412 Precondition Failed` |
| Version field in body | Echo `version` / `updatedAt` from the row you edited | `409 Conflict` |
| None | Escalate to API owner. Treat edits as last-write-wins and say so in the PR | none |

- Keep the token with the row in cache. Do not read it from a refetch that landed after the user started editing.
- `428 Precondition Required` means the API demands the header. Fix the client, not the UX.
- Error body carries the current server version or a `conflict` code per binding, so the UI can merge without another GET.

## Handle 409 / 412

1. Stop. Do not retry the same request.
2. Keep the user's attempted change in memory (mutation `variables`, form values).
3. Refetch the entity (or use the body from the error response).
4. Choose a path by edit size:

| Situation | UX |
| --------- | -- |
| Inline single-field edit, field differs | Show server value, message "Changed by someone else", offer **Apply my change again** (re-send with new version) or **Keep theirs** |
| Inline edit, field identical now | Drop the conflict, show the server value, no message |
| Form with several fields | Banner above the form with **Reload latest** and **Review differences**. Keep unsaved input until the user chooses |
| Destructive or workflow action (delete, approve) | Block, explain, refetch. User re-initiates on fresh data |

Copy: reason + fix per `@dx-ui` [microcopy-voice](../../dx-ui/references/microcopy-voice.md). Surface per [api-to-ux](../../fe-errors/references/api-to-ux.md) and [notifications-and-messaging](../../dx-ui/references/notifications-and-messaging.md): banner when persistent and needs a decision, toast only for dismissible inline cases.

## Refetch-and-merge vs reload

| Choice | Use when | Rule |
| ------ | -------- | ---- |
| **Merge** | Edited fields are disjoint from fields that changed | Merge per field. Show what changed. Re-send once with the new version |
| **Reload** | Same field changed, or merge rules are unclear | Discard local value only after the user confirms. Offer a copy of their text |
| **Block** | Workflow, money, permissions | No merge. Fresh data, user retries |

Never auto-merge text blobs. Never choose "mine wins" on the user's behalf without an explicit action.

## Optimistic + conflict

- On 409/412 the optimistic value is wrong by definition. Restore the server value (invalidate), then show the conflict UI. Never leave the guess on screen.

## Duplicates vs conflicts

`409` can also mean "already exists" or an idempotency-key replay. Read the API error `code` from the binding. A replayed idempotent create that returns the original result is success, not a conflict ([offline-and-retry](offline-and-retry.md)).

## Live conflict hint

When an event says the open entity changed ([polling-and-realtime](polling-and-realtime.md)) and the user has unsaved edits: do not overwrite the form. Show a banner "Updated by someone else. Reload". See [collaboration-surfaces](../../dx-ui/references/collaboration-surfaces.md).
