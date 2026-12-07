---
type: Architecture
description: Structure and runtime flow of yt-playlist-filter.user.js.
tags: [userscript, youtube, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One file, `yt-playlist-filter.user.js`, version 1.0.2. It is an IIFE.

## Dependencies

- `@require` yt-core-lib 1.4.0, exposed as global `Ytk`. If `Ytk` is missing, the script logs an error and stops.
- `Ytk.featureOn('filter', true)` can switch the script off.
- Grants: `GM_getValue`, `GM_setValue`, `GM_deleteValue`, `GM_registerMenuCommand`, `GM_xmlhttpRequest`, `@connect *`.

## Flow

1. `mount()` adds a **Filter** button with `Ytk.mountToolbar` when on a playlist surface (`/playlist` or a page with `ytd-playlist-panel-renderer`). It retries on `yt-navigate-finish` and `yt-page-data-updated`.
2. `openFilter()` opens `Ytk.panel` with a search input, a count line and a Clear button.
3. Input events set `query` and call `applySoon()` (120 ms debounce) then `paint()`.
4. `apply()` reads rows under `rowRoot()`, builds a haystack by scope, and sets or removes `data-ytpf-hidden="1"`.
5. `watch()` starts a `MutationObserver` on the row root only. It drops itself when the panel input leaves the DOM.
6. Escape, the Clear button, the panel close button and `yt-navigate-finish` clear the filter. Only `yt-navigate-finish` calls `drop()` (sets `view = null`, leaves the panel open, so later typing paints nothing). Clear and ✕ do not disconnect the observer.

## Row reading

Selectors: `yt-lockup-view-model`, `ytd-playlist-video-renderer`, `ytd-playlist-panel-video-renderer`.
`rowInfo()` prefers `Ytk.lockupToItem(node.data.lockupViewModel)`, then DOM selectors for title, channel and duration. Duration is not used by `apply()`.

## Settings

Stored under `Ytk.storeGet('settings')`: `filterScope` (`both`/`title`/`channel`), `filterUseRegex`, `filterReapply`.

## Gotcha

[LIKELY] `watch()` checks `raw().filterReapply` for truthiness. The form shows it as on, but the key stays undefined: core sets checkbox drafts only on `change`, and `onSave` (`Object.assign({}, before, next)`) reverts any toggle to the pre-open value. So the observer never starts, and saving cannot fix it. Needs a code fix (drop the `onSave` merge, default undefined to on in `watch()`). Not verified live.
