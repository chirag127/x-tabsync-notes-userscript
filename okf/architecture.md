---
type: Architecture
description: How TabSync Notes stores notes and syncs them across tabs.
tags: [userscript, scriptcat, cross-tab, storage]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One file, `x-tabsync-notes.user.js`, wrapped in an IIFE. It runs at `document-idle` on all http and https pages, with `@noframes`.

## Storage

- `tsn:note:<id>`: one key per note. Records are validated with `isValidNote` on read.
- `tsn:settings`: `notifyOnRemoteAdd`, `copyOnCapture`, `panelPos`.
- `tsn:signal`: a timestamp written on every note change. It is the broadcast channel.

## Sync

`startSync` subscribes to `tsn:signal` first, then to every existing note key. `syncSubscriptions` adds and removes per-note listeners as notes appear and vanish. `onChange` uses the `remote` flag so only other tabs notify. Notes from other tabs trigger `GM_notification` when `notifyOnRemoteAdd` is on.

## UI

- Menu commands via `GM_registerMenuCommand`: open panel, save page, save selection.
- Hotkey Alt+Shift+N toggles the panel, ignored while typing (`isTypingTarget`).
- The panel (`#tsn-panel`) is created on demand and removed on close. Its header is draggable. The position is saved as viewport fractions.
- ScriptCat toggles via `CAT_registerMenuInput`, feature-detected.
- All note text is set with `textContent`. Text is capped at 20000 characters (`MAX_TEXT`).
