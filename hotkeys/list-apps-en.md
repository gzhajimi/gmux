---
title: prefix+a — List windows by app
---

# prefix+a — Group windows by app and tile them

> **Languages** · [中文](list-apps-zh.md) · **English** · [日本語](list-apps-ja.md)

[← Back to settings help](../settings-help-en.md)

`prefix+a` opens a grid OSD that groups manageable windows by app: one card per app, showing its icon, name and window count. After selecting an app and pressing Enter, its windows are re-tiled across the display work areas (windows may be reassigned between displays); you can then click a window or use `prefix+q` region selection.

> Default chord: `a` · Config key: `list_apps` · Change in Settings → Hotkeys → Layout navigation

---

## Which windows are included

- **Windows**: only visible top-level windows on the current virtual desktop; a window must have no owner and must not be a tool window (`WS_EX_TOOLWINDOW`), a UWP `CoreWindow`, or DWM-cloaked. Minimized windows are included; an empty title does not exclude a window; gmux's own ordinary windows are also listed.
- On Windows, ordinary windows are grouped by process exe; UWP windows (`ApplicationFrameWindow` with an AUMID) are grouped by AUMID.
- **macOS**: Accessibility permission is required. The app list comes from NSWorkspace and excludes terminated apps, apps hidden with `Cmd+H`, and gmux itself.
- macOS includes only Accessibility windows that qualify: `AXWindow` role, with empty, standard-window or dialog subrole; at least 100×100 when not minimized; and correlated with the system window list to obtain a frame. Native-fullscreen windows and windows definitely in another Space are excluded. If Space membership cannot be read, the window is kept conservatively.
- On macOS, bundled apps are grouped by bundle ID (localized name and icon are preferred); bundle-less processes are grouped by app path or executable name.
- **macOS home desktop**: when `[engine] list_apps_switch_home` (default `true`) is enabled, every display is first settled back to its own home desktop before the window list is collected. Displays that need switching show a "switching to the home desktop" toast first; in shared-Spaces mode one authority display performs a single switch for the group. Settling stops at the first failure: a missing "Switch to Desktop N" shortcut or an unavailable desktop shows the corresponding toast and the OSD does not open for this press (displays already settled home are not rolled back).
- When `list_apps_switch_home` is disabled, desktops are not switched beforehand, but the Space filter above still applies: only windows in each display's home Space are listed, and native-fullscreen or other-Space windows still do not appear, so the list can be empty.

---

## Cards

- Each card is a 16:9 display-shaped rectangle.
- Each window adds one app-icon layer, cascaded down-right, capped at 4 layers; more windows still draw 4 layers. The base icon side is about half the card height, and the layer offset is a fixed ratio of that base side, so it does not shrink as more layers stack; when the card is too short, icons shrink to fit the stack.
- When no icon is available, the front layer shows the first character of the app name.
- The real window count is always shown at the top-right; the app name sits at the bottom.
- The cursor card is highlighted with a 3px red border and its count turns red as well.
- Apps are ordered by window count (most windows first), then by app name ascending (case-insensitive).
- When there are too many cards for one screen, the grid becomes scrollable with a scrollbar; the header shows matched apps / total apps, the right side shows the cursor position in scroll mode, and a no-results message appears when nothing matches.

---

## Browsing: move with hjkl

| Key | Action |
|---|---|
| `h` / `l` | Move cursor left / right |
| `k` / `j` | Move cursor up / down |
| `Enter` | Tile the app under the cursor |
| `x` | Close every window of the app under the cursor; the OSD stays open and the card is removed |
| `d` | Minimize every window of the app under the cursor; the OSD stays open and the card is removed |
| `Esc` | Cancel and close the OSD |
| `/` | Enter search mode |
| **Mouse left/middle/right click** anywhere (browsing) | Cancel and close the OSD (the click is **not** swallowed) |
| **Mouse left/middle/right click** anywhere (search) | Same as `Esc`: discard the query and return to the full list; the OSD stays open (the click is still not swallowed) |

`x` behaves like the taskbar's "Close all windows": it immediately removes the app card from the list and posts a close request to each of its windows that still exists instead of force-killing the process. Apps may prompt to save or refuse to close. The OSD does **not** close with it; it stays open on the remaining cards. After the last card is removed, the no-results state is shown; pressing `x` again does nothing, and `Esc` or a click closes the OSD. If a closed window belongs to the current on-screen layout, it is evicted from that layout as well.

`d` behaves like the taskbar's "Minimize all windows": it immediately removes the app card from the list and minimizes each of its windows that still exists. Windows are not closed and the app keeps running; minimized windows still appear the next time `prefix+a` opens. The OSD does **not** close with it; it stays open on the remaining cards. After the last card is removed, the no-results state is shown; pressing `d` again does nothing, and `Esc` or a click closes the OSD. If a minimized window belongs to the current on-screen layout, it is evicted from that layout as well (matching [`prefix+d`](collapse-region-en.md) region collapse).

There is no digit shortcut for choosing cards: digits in browsing mode and `Tab` do nothing; Space also has no action (but does reset the timer).

The timeout countdown is reset only by keys actually mapped to session actions: `h` / `j` / `k` / `l`, `x`, `d`, `/` and Space in browsing mode, and accepted input characters, `Backspace`, Space, `Enter` and `Esc` in search mode. Unmapped keys (such as digits and `Tab` while browsing, or `/` and unsupported characters in search) neither act nor reset the timer. In browsing mode `Enter` and `Esc` end the session and close the OSD immediately; `x` and `d` do not close it, and `Enter` / `Esc` in search only switch between search and browsing without closing the OSD.

The default is 30000 ms, configured by `[hotkey] layout_list_timeout_ms` (Settings → Hotkeys → Advanced → LAYOUT LIST OSD limit, shared with `prefix+w`). The effective wait is `max(configured, 500 ms)` on Windows; macOS additionally caps it at 10000 ms (`min(max(configured, 500 ms), 10000 ms)`), so the default 30 seconds actually closes after about 10 seconds on macOS. A timeout is treated as cancel: it only closes the OSD and neither tiles nor closes windows.

---

## Search mode (`/`)

- Search input accepts ASCII only; it cannot directly accept non-ASCII text such as Chinese or Japanese. Chinese app names or window titles can still be matched via pinyin.
- Accepted characters: `a`-`z` (entered as lowercase regardless of Shift, with case-insensitive matching), unshifted `0`-`9` (with Shift: `)!@#$%^&*(`), and ``; = , - . ` [ \ ] '`` plus their shifted forms ``: + < _ > ~ { | } "``. `/` is always reserved and is never inserted into the query; other characters do nothing.
- The query matches the **app name** and **any window title** of the app. Matching is a case-insensitive contiguous literal substring; text containing Han characters also supports contiguous full pinyin and contiguous pinyin initials, using the primary reading of each Han character while non-Han characters are kept as-is in the pinyin string. Text without Han characters matches literally only; there is no sparse subsequence fuzzy matching.
- `Backspace` deletes the last character. In search mode `x` and `d` are ordinary query characters and never close or minimize windows; digits are also query characters with no digit selection. Committing the filter returns to browsing, where `x` and `d` work again.
- Space is special: with an empty query it does nothing. Otherwise it tries appending one space to the query. If that still matches at least one app, the space is inserted and search stays active. If appending a space matches nothing, search ends: when the current filtered list is non-empty, the original query is kept and the OSD returns to browsing; when the current list is empty, it does nothing and stays in search.
- `Enter` only commits the filter; it never tiles. When there are matches, it exits search input, keeps the query, and returns to browsing over the filtered list (a second `Enter` tiles the cursor card). With no matches it is a no-op and search stays open. The query is retained after commit, so pressing `/` again re-enters search with it.
- `Esc` (or a mouse click in search mode) discards the query and returns to browsing over the full list while the OSD stays open; press `Esc` again to close the OSD.
- Every query change, commit or discard resets the cursor to the first card / first row.

---

## Tiling rules

Pressing `Enter` in browsing mode closes the OSD and lays out every window of the app under the cursor (with no cards, it only closes the OSD):

- **Initial display**: each window is assigned to the display containing the center of its restore rect (normal rect); if the center is on no display, it falls back to the primary display.
- **Cross-display balancing**: given the average `n / display count`, displays holding more than `ceil(n / display count)` windows hand their excess windows to displays below the average, each time moving the window whose center is closest to the target display's center. Windows can therefore move to another display.
- **Per-display grid**: each display fits its own windows into a grid filling its work area (the taskbar stays uncovered). The grid tries row counts with `columns = ceil(windows / rows)` and picks the best weighted score from the log-ratio deviation of cell aspect from a target ratio plus a penalty for the empty-cell fraction; ties prefer fewer empty cells, a row count closer to `sqrt(n)`, then fewer rows. Portrait displays are computed transposed. A single window fills the whole work area.
- **Cells and stacking order**: within a display, windows fill grid cells in ascending stable window-ID order, while the final placement list keeps the original window order; the group is then raised back-to-front so the first planned window ends on top.
- Minimized / maximized windows are restored before placement; **windows of other apps are not moved**.
- **Stacking and focus**: Windows only adjusts Z order without activating or stealing focus; after placement completes, macOS activates and focuses the first planned window that was actually placed (if the job was canceled or nothing was placed, it neither raises nor focuses).
- **Placement failures**: Windows skips windows that disappeared before tiling and restores/moves the rest one by one; a move failure does not abort the run, and that window is still recorded in the temporary layout (it may not reach its target cell). On macOS, when the plan is non-empty, `Enter` first installs a temporary layout from the planned windows (so `prefix+q` is usable while placement runs), then hands the plan to a background worker that resolves Accessibility targets and writes frames in a batch, skipping windows that vanished, are inaccessible, or have no usable current frame; when the job finishes, the temporary layout is replaced with the windows whose placement was actually dispatched, and cleared if none were. While that background job is running, scene-mutating Restore, Swap displays and region actions (focus/cycle/fullscreen/collapse/split/close) are skipped; `prefix+q` can still show region numbers.

---

## Temporary layout after tiling

Once the tiling result includes at least one window, those windows form a **temporary in-memory layout**; nothing is written to any binding:

- Press `prefix+q` right away to see region numbers (ordered by display, then by y and x coordinates); `prefix+z / g / c / x / d` work as they do on a real layout, and both region-selection orders after `prefix+q` (number first or action key first) work for those actions too.
- The temporary layout **does not appear in `prefix+w`** and takes no part in the `prefix+n / p / l` sequence or its highlighting.
- Confirming another tile in `prefix+a` (or tiling with `prefix+t`) first clears the old temporary layout and keeps only the latest result; applying any real layout (any binding) leaves and clears the temporary layout.
- If you turn fullscreen on inside the temporary layout, leaving the temporary layout first restores those fullscreen-overridden windows to their original region rects before clearing/entering the new layout.
- When a tiled window is closed or reclaimed (`prefix+x / d`, or `x` / `d` on its card in `prefix+a`), empty slots behave as in a real layout: the region slot and its number are kept, the region is simply empty.
- `prefix+r` and `prefix+f` do not act on a temporary layout (explicit no-ops). `prefix+m` **does** act on it, including explicit display swap and quick swap `prefix+m m`: `m m` in a temporary layout always swaps displays 1 and 2 (it needs at least two displays, otherwise it shows a prompt); before swapping, the involved displays are settled to their home desktops (a failure shows a prompt and aborts), then region subtrees on the source/target displays move to the opposite display and are regridded into the new work area while keeping region numbers, slots, app metadata and fullscreen state.

---

## When it is unavailable

- If the default chord `a` is claimed by another explicit action or a binding key, `list_apps` is silently disabled (no error, no override). Rebind it to a free chord in Settings → Hotkeys; an explicitly configured chord that collides with another action or binding fails config validation.
- On macOS, if Accessibility permission is missing or was revoked, an Accessibility-permission toast is shown and the OSD does not open.
- On macOS with `list_apps_switch_home` enabled, if not every display can be settled to its home desktop (for example an unavailable desktop or a missing "Switch to Desktop N" shortcut), the corresponding toast is shown and the OSD does not open.
- On macOS, if an in-progress placement cannot quiesce in time, this `prefix+a` press is skipped and the OSD does not open.
- If no groupable windows are collected, or no display information is available, the OSD does not open.

---

## See also

- [`prefix+w`](list-layouts-en.md): switch layouts (same OSD shell and shared timeout setting).
