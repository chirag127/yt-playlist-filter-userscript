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
- **Duration from a bare anchor.** Lockup rows show length in a badge anchor, matched by `/^\d{1,2}:\d{2}(?::\d{2})?$/`.
- **Stop keydown propagation.** Typing in the input must not trigger player shortcuts.
- **Keep the AI grants.** The shared settings popup needs `GM_xmlhttpRequest` and `@connect *`.
- **Merge on save.** Core `openSettings` drops unknown keys, so `onSave` merges the previous settings back.
- **Closing the panel clears the filter.** Rows must not stay hidden behind a query the user cannot see.
- **Core pinned to 1.4.0.** Older cores drew duplicate toolbars.
