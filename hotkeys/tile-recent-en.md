---
title: prefix+t — Tile recent windows
---

# prefix+t — Tile your most recently used windows

> **Languages** · [中文](tile-recent-zh.md) · **English** · [日本語](tile-recent-ja.md)

[← Back to settings help](../settings-help-en.md)

`prefix+t` tiles the N most recently used windows across your displays: the more recently you used a window, the earlier it appears and the higher it sits, so you can spot it and click it right away. It's for the moment when the few windows you were just using are scattered around and you want them laid out together to pick one.

> Default chord: `t` · Config key: `tile_recent` · Change in Settings → Hotkeys → Layout navigation

---

## Choosing a count: press a digit within 1 second

After `prefix+t`, you have about **1 second** to choose the count:

| Press next | Result |
|---|---|
| Digit `1`–`9` | Tiles that many windows immediately |
| `0` | Tiles 10 windows immediately |
| `a` | Tiles every window in the `prefix+a` panel immediately |
| `Enter` | Tiles the default count immediately |
| `Esc` | Cancels; the key is swallowed and neither switches desktops nor tiles |
| Any other key | Cancels (exceptions below) and likewise neither switches desktops nor tiles; on Windows the key passes through to the foreground window, while on macOS mapped keys are swallowed instead |
| Nothing (after ~1 second) | Tiles the default count |

- `a` ignores the count and does not pick windows by recency: the window set is every window listed in the `prefix+a` panel (including minimized ones). The grid is still chosen from the window count, extrapolating the same formula beyond 12 windows. On Windows, windows gmux cannot move (e.g. elevated ones) still count in the set and leave their cell empty.
- The count is a single digit; pressing it runs the tiling right away, with no Enter needed.
- If you ask for more windows than there are candidates, it tiles whatever is available.
- On Windows, pressing a modifier key by itself (Ctrl / Shift / Alt / Win, etc.) passes through without cancelling, and the count window keeps waiting; on macOS, keys that have no chord mapping (arrows, F-keys, modifiers, etc.) are swallowed and ignored, and the count window keeps running until timeout or the next mapped key.

---

## The default count

`[engine] recent_tile_count` decides the "default count":

| Value | Windows tiled |
|---|---|
| `"auto"` (default) | 1 / 2 / 3 displays → 3 / 4 / 5 windows; 4 → 5; 5 and up → one per display |
| An integer `1`–`10` | A fixed count |

Change it in Settings → System → Engine → "Default recent-window tile count". Pressing Enter, or letting the 1-second window time out, uses this same number. Config parsing accepts only `"auto"` or an integer `1`–`10`; other values are rejected.

---

## How "recent" is recorded

- The order comes only from windows **you operated yourself**: a left click on a window, or a successful `prefix+g` focus, records that window at the front.
- Operating the same window again only moves it back to the front; it never appears twice. The list keeps at most 128 windows and drops the oldest entry when it overflows.
- Alt+Tab / Cmd+Tab, apps activating themselves, and gmux placing windows never change the order.
- Windows that were never recorded come after the known ones: on Windows, in the current stacking order (topmost first); on macOS, by on-screen front-to-back order (topmost first, falling back to enumeration order if the on-screen list is unavailable), with minimized or off-screen windows after the rest.
- Closed windows drop out of the list automatically.

---

## Which windows are included

- **Windows**: only visible top-level windows on the current virtual desktop; excluded are owned windows (dialogs, tooltips, etc.), `WS_EX_TOOLWINDOW` tool windows, the inner UWP `Windows.UI.Core.CoreWindow` (the `ApplicationFrameWindow` frame is kept), DWM-cloaked / other-virtual-desktop windows, and gmux's own windows.
- **macOS**: only `AXWindow` windows on each display's home Space; excluded are non-`AXWindow` windows, windows whose subrole is not empty / `AXStandardWindow` / `AXDialog` (toolbars, popovers, etc.), windows with either side under 100×100 when a frame is available (minimized windows with no frame are not excluded for this), native fullscreen windows, apps hidden with `Cmd+H`, and gmux's own windows.
- **Minimized windows are included**: they are restored before being tiled.

---

## Platform notes

- **Windows**: windows that run at a higher integrity level than gmux (elevated windows, which UIPI refuses to place) are excluded from the candidates. After tiling, only the stacking order is adjusted; nothing is focused automatically.
- **macOS**: candidates are ordinary windows on each display's home Space. On `prefix+t`, it first checks Accessibility permission (if revoked, shows a toast and stops), then cancels and waits for any in-progress placement to settle (on timeout it silently skips), and then enters the 1-second count phase without switching desktops. Only after the count is confirmed (digit 1–9, `0` = 10, `Enter`, or the timeout default) does it unconditionally settle all displays back to their home desktops, then tile; if settling fails it shows the home-desktop failure toast and skips tiling this time. `Esc` or another cancel key (or a cancelled count) neither switches desktops nor tiles. Recent-window recording is paused during quiesce, settling, and tiling so foreground events from switching do not reorder the candidates. Placement runs asynchronously in a background job; while the job is pending, actions that would change the current layout (such as `prefix+r`, `prefix+m`, and region actions) are skipped, while `prefix+q` still shows the temporary layout. When placement finishes, the most recently used window is focused automatically. The provisional placeholder layout while the job runs is not recorded in the `prefix+l` history; the scene is recorded when the job finishes and the final layout is installed.

---

## Tiling rules

Tiling reuses the same grid and placement pipeline as `prefix+a`:

- Within each display it picks rows and columns from the window count and fills the work area (without covering the taskbar). Rows × columns may exceed the number of windows: 5 windows can become 2 rows × 3 columns, leaving the trailing cells empty.
- A window is first assigned to its original display by the center of its restore rect (falling back to the primary display when the center is on none). If a display has more windows than ceil(total windows / displays) (rich) and another has fewer than total windows / displays (pool), the tail-most (least recently used) window moves from the richest rich display to the emptiest pool display, repeating until no rich or pool display remains; the target need not have been empty, and recently used windows stay first.
- A single window fills that display's whole work area.
- Minimized / maximized windows are restored before placement.
- After placement the group is raised above ordinary windows, with the **most recently used window on top**.
- Other windows are not moved. Windows does not focus anything automatically; macOS brings the most recently used window to the foreground and focuses it.
- Within one display, windows are pinned to cells by window identity, so clicking around never shuffles an already-tiled set; which display a window lands on depends on the recent order and restore positions, so the overall layout can change.

---

## The temporary layout after tiling

After a successful tile is finally installed, the placed windows form an in-memory **temporary layout** (nothing is written to any binding), with the same behavior as after a `prefix+a` tile; it is also a returnable history node:

- `prefix+q` immediately shows each region's number; region actions such as `prefix+z / g / c / x / d` work as usual.
- `prefix+m` (swap displays) also applies to the temporary layout.
- The temporary layout **does not appear in `prefix+w`** and is not part of the `prefix+n / p` sequence or highlighting; while a temporary layout is current, `prefix+n` starts from the first item and `prefix+p` from the last.
- Entering the temporary layout makes it the current scene and the scene you came from the `prefix+l` return target: pressing `prefix+l` inside it returns to the previous scene, and after leaving you can return to it with `prefix+l`; returning restores it exactly as you left it (splits / swaps / fullscreen / selection / slot memory), with windows that were marked fullscreen physically restored to their normal region rects on leaving and fullscreened again on return. On macOS, returning first settles the displays involved to their home desktops; a failure shows the home-desktop failure toast and abandons the return.
- Running `prefix+t` again (or `prefix+a` / `prefix+u`) to tile a new temporary layout makes the old one the `prefix+l` return target until it is evicted from the two history slots (or a reset such as a display topology change, config reload, or licensing-tier recompile discards it).
- `prefix+r / f` do not apply to temporary layouts.
- After a tiled window is closed or collapsed (`prefix+x / d`), its region slot and number remain, just with no window in it.

---

## When it does nothing

- If `tile_recent` is left at its default and `t` is already taken by another action or a binding key, `tile_recent` is disabled automatically (no error, no override). If `tile_recent` is configured explicitly with a chord that conflicts with another action or binding key, config validation reports an error. Pick a free chord for it in Settings → Hotkeys.
- Setting `tile_recent = ""` (or `nochord`) explicitly disables it.
- If the current desktop has no windows that can be tiled, it silently skips.
- On macOS, if Accessibility permission has been revoked, it shows a toast and skips; if settling all displays back to their home desktops fails after the count is confirmed, it shows the home-desktop failure toast and skips; if waiting for an in-progress placement to settle times out, it silently skips.

---

## Related

- [`prefix+a`](list-apps-en.md): pick one app and tile all of its windows.
- [`prefix+q`](show-regions-en.md): show region numbers after tiling and continue with region actions.
- [`prefix+g`](focus-region-en.md): windows focused this way also feed the recent order.
