# Chunk-load recovery

After a deploy, open tabs may request old lazy chunks that 404.

## Client behavior

1. Detect failed dynamic `import()` / chunk load error (binding helper or known error name).
2. **Reload once** (sessionStorage flag) to fetch the new shell/manifest.
3. If still failing → P7 fallback + report (do not infinite reload).

Only reload for a positively identified chunk failure, and avoid losing unsaved work: preserve it through a binding-approved mechanism or show a manual recovery action. If storage is unavailable or writing the guard fails, do not automatically reload. Scope the guard to the failing release and clear it only after confirmed successful recovery, not on initial shell startup. See [MDN sessionStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage).

## Platform handoff

CDN/platform should keep previous assets for a soak window. Document owner in binding; FE does not invent CDN rules.

## Related

Lazy route ownership: `@fe-architecture` [code-splitting](../../fe-architecture/references/code-splitting.md).
