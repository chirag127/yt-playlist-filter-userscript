> Maintained in [chirag127/yt-playlist-filter-userscript](https://github.com/chirag127/yt-playlist-filter-userscript). [Install](https://raw.githubusercontent.com/chirag127/yt-playlist-filter-userscript/main/yt-playlist-filter.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# YT Playlist Filter

A live filter for a playlist: type, and every row whose title or channel does not match is
hidden. Press **Escape** to clear.

Works on both playlist surfaces, which is the part naive filters miss:

- `youtube.com/playlist?list=…`
- the playlist panel beside a video (`ytd-playlist-panel-renderer`)

## Use it

1. Click **Filter** on the shared toolbar.
2. Type. Rows hide as you type; the panel shows `N / M rows shown`, or `Filtering is off` while the query is empty.
3. **Escape** clears the filter. There is also a *Clear filter* button.

Rows are only hidden (`display:none` via a data attribute). Nothing is deleted, moved or
written to YouTube.

Re-applying to rows YouTube pages in later is meant to use one debounced `MutationObserver`
on the playlist root. In the current code it does not start (see Limits). When it does run,
it is not dropped by the ✕ or Clear button; it disconnects on the next mutation after the
panel input is gone, or on in-app navigation.

## Settings

One entry — **Settings…** — opens the shared settings popup.

| Field | Default | Purpose |
|---|---|---|
| Match against | both | `both` = title + channel, `title`, `channel` |
| Treat the query as a regular expression | off | invalid patterns fall back to plain text with a toast |
| Re-apply as more rows load | shown as on | intended to follow newly rendered rows; see Limits |

## Limits

- [LIKELY, static read] Settings do not persist. Core 1.4.0 already merges and saves the
  draft, then `onSave` rewrites the blob as `Object.assign({}, before, next)`, where `before`
  is the blob from when the menu opened and `next` holds only core keys. This restores
  `filterScope`, `filterUseRegex` and `filterReapply` to their pre-open values.
- [LIKELY] Because `filterReapply` stays undefined, the observer never starts and newly
  paged-in rows are not filtered until you type again.

- Loaded rows only. A filter cannot hide a row YouTube has not rendered yet.
- Closing the panel with its ✕ clears the filter, as does any in-app navigation. Navigation does not close the panel; if it stays open,
  typing does nothing until you reopen Filter. If another
  script replaces the shared panel, rows can stay hidden — reopen Filter and press Escape.

## Install

Follow the [install guide](https://github.com/chirag127/userscript-install-guide). The script
`@require`s [yt-core-lib](https://github.com/chirag127/yt-core-lib), which is never installed
on its own.

## Docs

Repo knowledge lives in [`okf/index.md`](okf/index.md). Collection documentation is in the
[userscripts catalog](https://github.com/chirag127/userscripts).

## Run and test

There is no build and no package manifest. The script runs in a userscript manager.

```bash
node --check yt-playlist-filter.user.js              # syntax only, prints nothing on success
grep -c "GM_registerMenuCommand(" yt-playlist-filter.user.js   # must print 1
grep -c "innerHTML" yt-playlist-filter.user.js                 # must print 0 (grep exits 1 here)
```

Live behavior needs a manual test on `/playlist` and on a watch page with a playlist panel.

## Project layout

| Path | Purpose |
|---|---|
| `yt-playlist-filter.user.js` | The whole userscript (metadata block and code) |
| `AGENTS.md` | Rules for agents editing this repo |
| `okf/` | Local knowledge bundle (architecture, commands, decisions) |
| `LICENSE` | MIT |
