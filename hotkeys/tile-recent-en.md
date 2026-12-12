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
| `Enter` | Tiles the default count immediately |
| `Esc` | Cancels; the key is swallowed |
| Any other key | Cancels; that key passes through to the foreground window |
| Nothing (after ~1 second) | Tiles the default count |

- The count is a single digit; pressing it runs the tiling right away, with no Enter needed.
- If you ask for more windows than there are candidates, it tiles whatever is available.

---

## The default count

`[engine] recent_tile_count` decides the "default count":

| Value | Windows tiled |
|---|---|
| `"auto"` (default) | 1 / 2 / 3 displays → 3 / 4 / 5 windows; 4 → 5; 5 and up → one per display |
| An integer `1`–`10` | A fixed count |

Change it in Settings → System → Engine → "Default recent-window tile count". Pressing Enter, or letting the 1-second window time out, uses this same number.

---

## How "recent" is recorded

- The order comes only from windows **you operated yourself**: a left click on a window, or a successful `prefix+g` focus, records that window at the front.
- Operating the same window again only moves it back to the front; it never appears twice.
- Alt+Tab / Cmd+Tab, apps activating themselves, and gmux placing windows never change the order.
- Windows that were never recorded come after the known ones, in the current stacking order (topmost first).
- Closed windows drop out of the list automatically.

---

## Which windows are included

- Only ordinary top-level windows on the **current desktop**; windows on other virtual desktops / Spaces are excluded.
- **Minimized windows are included**: they are restored before being tiled.
- System windows, tool windows and dialogs are excluded.

---

## Platform notes

- **Windows**: windows that run at a higher integrity level than gmux (elevated windows, which UIPI refuses to place) are excluded from the candidates.
- **macOS**: candidates are ordinary windows on each display's home Space. If Settings → System → Engine → "Switch to the home desktop before opening the app list" is on, `prefix+t` also switches the displays back to their home desktops first; if that fails it shows a toast and skips. It also shows a toast and skips if Accessibility permission has been revoked.

---

## Tiling rules

Tiling reuses the same grid and placement pipeline as `prefix+a`:

- Within each display it picks rows and columns from the window count and fills the work area (without covering the taskbar).
- A window is first assigned to its original display by the center of its restore rect. If windows concentrate on some displays while others sit empty, it moves the windows at the tail of the recent order (the least recently used) to the empty displays, so recently used windows are the ones that stay.
- A single window fills that display's whole work area.
- Minimized / maximized windows are restored before placement.
- After placement the group is raised above ordinary windows, with the **most recently used window on top**.
- Other windows are not moved, and nothing is focused automatically; just click the window you want.
- The same set of windows lands in the same cells every time (cells are pinned by window identity), so clicking around never shuffles an already-tiled set.

---

## The temporary layout after tiling

After a successful tile, the placed windows form an in-memory **temporary layout** (nothing is written to any binding), with the same behavior as after a `prefix+a` tile:

- `prefix+q` immediately shows each region's number; region actions such as `prefix+z / g / c / x / d` work as usual.
- The temporary layout **does not appear in `prefix+w`** and is not part of the `prefix+n / p / l` sequence or highlighting.
- Running `prefix+t` again (or `prefix+a`) replaces the temporary layout, keeping only the latest one; applying any real layout (binding) clears it.
- `prefix+r / f` do not apply to temporary layouts.

---

## When it does nothing

- If `t` is already taken by another action or a binding key, `tile_recent` is disabled automatically (no error, no override). Pick a free chord for it in Settings → Hotkeys.
- If the current desktop has no windows that can be tiled, it silently skips.
- On macOS, if Accessibility permission has been revoked, it shows a toast and skips.

---

## Related

- [`prefix+a`](list-apps-en.md): pick one app and tile all of its windows.
- [`prefix+q`](show-regions-en.md): show region numbers after tiling and continue with region actions.
- [`prefix+g`](focus-region-en.md): windows focused this way also feed the recent order.
