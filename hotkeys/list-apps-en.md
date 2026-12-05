---
title: prefix+a — List windows by app
---

# prefix+a — Group windows by app and tile them

> **Languages** · [中文](list-apps-zh.md) · **English** · [日本語](list-apps-ja.md)

[← Back to settings help](../settings-help-en.md)

`prefix+a` opens a grid OSD that groups the windows on the current desktop by app: one card per app, showing its icon, name and window count. Picking an app and pressing Enter tiles all of its windows on the displays they came from, so you can just click the one you want.

> Default chord: `a` · Config key: `list_apps` · Change in Settings → Hotkeys → Layout navigation

---

## Which windows are included

- Only windows on the **current virtual desktop**; windows on other virtual desktops are excluded.
- **Minimized windows are included**: they are restored before being tiled.
- Windows are grouped per process: all windows of the same exe share one card; UWP apps are grouped by their app identity (AUMID).
- System windows, tool windows and dialogs are excluded.

---

## Cards

- Each card is a 16:9 display-shaped rectangle.
- Each window adds one app-icon layer, offset down-right and capped at 6 layers; the offset shrinks as layers pile up.
- The real window count is always shown at the top-right; the app name sits at the bottom.
- The cursor card is highlighted with a red border and the count follows the accent color.
- Apps are ordered by window count (most windows first), then by app name ascending.

---

## Browsing: move with hjkl

| Key | Action |
|---|---|
| `h` / `l` | Move cursor left / right |
| `k` / `j` | Move cursor up / down |
| `Enter` | Tile the app under the cursor |
| `x` | Close every window of the app under the cursor, then close the OSD |
| `Esc` | Cancel and close the OSD |
| `/` | Enter search mode |
| **Mouse left/middle/right click** anywhere | Cancel and close the OSD (the click is **not** swallowed) |

`x` behaves like the taskbar's "Close all windows": it posts a close request to each window instead of force-killing the process. Apps may prompt to save or refuse to close; the OSD closes immediately either way.

Every key press resets the timeout; Enter, `x` or Esc closes immediately. The OSD auto-closes after 30 seconds by default (Settings → Hotkeys → Advanced → LAYOUT LIST OSD limit, shared with `prefix+w`).

---

## Search mode (`/`)

- Typing letters, digits, spaces or punctuation narrows the list.
- The query matches the **app name** and **any window title** of the app; Chinese titles match by pinyin.
- `Backspace` deletes the last character.
- In search mode `x` is an ordinary query character and never closes windows; commit the filter to return to browsing first.
- `Enter` commits the filter and returns to grid browsing (a no-op when nothing matches).
- `Esc` clears the query and returns to the full list; press `Esc` again to close.

---

## Tiling rules

After Enter, the OSD closes and every window of the app is laid out as follows:

- Windows **stay on the display they were on** (the center of the window's restore rect decides; the primary display is the fallback).
- Each display grids its own windows: columns = ceil(sqrt(n)), filling the work area (the taskbar stays uncovered).
- A single window fills the whole work area of its display.
- Minimized / maximized windows are restored before placement.
- **Windows of other apps are not moved.**
- Nothing is focused automatically; click the window you want. Other tiled windows stay where they were placed.
- Windows that cannot be moved (e.g. elevated windows) are skipped; the rest are still tiled.

---

## Temporary layout after tiling

A successful tiling forms a **temporary in-memory layout** out of the windows it placed; nothing is written to any binding:

- Press `prefix+q` right away to see the region numbers; `prefix+z / g / c / x / d`, and both region-selection orders after `prefix+q` (number first or action key first), work exactly as they do on a real layout.
- The temporary layout **does not appear in `prefix+w`** and takes no part in the `prefix+n / p / l` sequence or its highlighting.
- Tiling another app with `prefix+a` replaces it — only the most recent temporary layout is kept. Applying any real layout (any binding) clears it.
- When a tiled window is closed or reclaimed (`prefix+x` / `d`), empty slots behave as in a real layout: the region slot and its number are kept, the region is simply empty.
- `prefix+r / m / f` do not act on a temporary layout.

---

## When it is unavailable

- If `a` is already claimed by another action or a binding key, `list_apps` is disabled automatically (no error, no override). Rebind it to a free chord in Settings → Hotkeys.
- If the current desktop has no groupable windows, the OSD does not open.

---

## See also

- [`prefix+w`](list-layouts-en.md): switch layouts (same OSD shell, search and timeout behavior).
