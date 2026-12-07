---
type: Playbook
description: Offline checks for yt-playlist-filter and their healthy output.
tags: [userscript, checks]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

No package manifest, build or test suite exists. Run from the repo root. Verified 2026-12-07.

## Syntax check

```bash
node --check yt-playlist-filter.user.js
```

Healthy output: nothing, exit code 0.

## Exactly one menu command

```bash
grep -c "GM_registerMenuCommand(" yt-playlist-filter.user.js
```

Healthy output: `1`

## No innerHTML

```bash
grep -c "innerHTML" yt-playlist-filter.user.js
```

Healthy output: `0` (grep exits 1 when the count is 0).

## Live test

Manual. On `/playlist` and on a watch page with a playlist panel: type, scroll to load more rows, press Escape.
