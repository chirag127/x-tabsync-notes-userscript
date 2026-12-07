---
type: Playbook
description: Commands to check and release the userscript.
tags: [commands, verification, release]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

There is no package.json, build or test suite.

## Syntax check

```sh
node --check x-tabsync-notes.user.js && echo SYNTAX_OK
```

Healthy output (verified 2026-12-07):

```text
SYNTAX_OK
```

## Manual sync test

Install the script in ScriptCat. Open two tabs. Save a note in one tab. Healthy result: the note appears in the other tab's panel and a notification shows there only.

## Release

Bump `@version` in the metadata block and push to `main`. Managers update from the raw `@updateURL`.
