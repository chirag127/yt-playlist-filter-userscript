---
type: Reference
description: Design decisions behind yt-playlist-filter, taken from the code and AGENTS.md.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- **Hide with one attribute and one CSS rule.** Inline styles are lost when YouTube re-renders a row. The attribute and stylesheet survive and are easy to reverse.
- **Narrow observer.** It watches only the playlist root, is debounced, and disconnects when the panel is gone. Do not widen it to `document.body`.
- **Read three row shapes.** New lockup rows and two legacy renderers are all read.
- **Duration is read but unused.** `rowInfo()` reads length (including a bare badge anchor via `DURATION_RE`), but `apply()` matches only title and channel.
- **Stop keydown propagation.** Typing in the input must not trigger player shortcuts.
- **Keep the AI grants.** The shared settings popup needs `GM_xmlhttpRequest` and `@connect *`.
- **Merge on save (outdated).** Written for core 1.3.0, which dropped unknown keys. Core 1.4.0 merges itself, and this `onSave` now reverts script keys to their pre-open values [LIKELY, static read]. A code fix is pending.
- **Closing the panel clears the filter.** Rows must not stay hidden behind a query the user cannot see.
- **Core pinned to 1.4.0.** Duplicate toolbars were a 1.2.0 issue; 1.3.0 already reuses `.ytk2-bar`. The visible 1.3.0 to 1.4.0 difference is that `openSettings` merges the stored blob on save. [GUESS] that merge was the reason for the pin.
