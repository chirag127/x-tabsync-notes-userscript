---
type: Reference
description: Design decisions and verified lessons for TabSync Notes.
tags: [decisions, gotchas, scriptcat]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- One storage key per note. A single array key loses concurrent writes.
- Sync uses shared storage plus change listeners. A userscript cannot enumerate tabs, and polling is not used.
- `GM_addValueChangeListener(null, ...)` registers but never fires in ScriptCat. A `tsn:signal` broadcast key is used instead.
- The signal value is a timestamp, so managers that drop identical values still fire.
- `GM_log` is absent in ScriptCat. Diagnostics go through a guarded `diag` wrapper.
- Deletions arrive with `newValue` undefined. `isValidNote` runs before any notification.
- No presence or "last seen" tracking of other people. This is permanently out of scope.

Source: `AGENTS.md` and comments in `x-tabsync-notes.user.js`.
