# x-tabsync-notes

Single-file userscript. `x-tabsync-notes.user.js` at repo root IS the product. No build, no deps, no bundler.

## Method (best method — do not revert to polling or tab enumeration)

A userscript **cannot enumerate open tabs**. Cross-tab state is therefore built as *shared
storage plus a change subscription*, never as tab discovery or polling:

- Subscribe with `GM_addValueChangeListener` to named note keys and the `tsn:signal`
  broadcast key, not a null catch-all. `remote === true` distinguishes another tab
  from a local write and prevents self-notifications.
- One storage key **per note** (`tsn:note:<uuid>`). A single array key loses writes when two
  tabs add concurrently — last write wins with no merge.

## Rules

- One file, zero deps. Bump `@version`; keep `@updateURL`/`@downloadURL` on raw `main`.
- **Validate every stored record on read.** Data survives script updates and may be from an
  older schema; one corrupt note must not break the panel.
- **Never `innerHTML` note text.** Notes are arbitrary user input. Use `textContent`.
- Inject the panel **only on demand** and remove it on close. Nothing on the page when idle.
- Prefix every injected class (`tsn-`) and every storage key (`tsn:`) to avoid collisions.
- `CAT_registerMenuInput` is ScriptCat-only — always feature-detect it so the script still
  runs under Tampermonkey/Violentmonkey on defaults.
- Guard hotkeys with an `isTypingTarget` check; never bind a bare key.

## Out of scope (permanent)

Do not add presence or "last seen" tracking of third parties. This script shares **your**
notes between **your** tabs. Reconstructing another person's activity timeline is
surveillance and is refused regardless of the requesting user's access to the underlying
metadata.

### Learned the hard way (both cost real debugging time)

- **`GM_log` does not exist in ScriptCat.** Calling it unguarded throws
  `ReferenceError: GM_log is not defined`, which kills everything after it — in the first
  version this silently disabled cross-tab sync while the panel still rendered, so the
  failure looked like "sync is broken" rather than "the script died". Never call a `GM_*`
  without a feature check.
- **`GM_addValueChangeListener(null, …)` registers but never fires.** It returns an id and
  then stays silent; there is no working catch-all. Verified empirically. The fix is a
  **broadcast key**: every note write also writes `tsn:signal` with a fresh timestamp, and
  every tab subscribes to that one key. That is what makes a tab hear about notes created
  after it loaded, with no polling.
- A deletion arrives as a change whose `newValue` is `undefined`. Check `isValidNote` before
  announcing anything, or every delete fires a notification with `undefined` text.
- The signal value must be a **timestamp**, not a constant: a manager that de-duplicates
  identical consecutive values would swallow the event.

## Install docs
Shared guide: https://github.com/chirag127/userscript-install-guide — link it, never duplicate install steps.

## Test
Install the reviewed artifact through the normal approval flow, open two tabs, use the menu to save a note, confirm the second tab
receives it and that the first tab does not notify itself.

## Why this file remains

These rules preserve this script's platform-specific behavior and compatibility boundaries; the collection guide does not define them.

## Local syntax check

Run `node --check x-tabsync-notes.user.js` from this repository. This checks syntax, not installed or live-site behavior.
