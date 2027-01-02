---
title: prefix+u — Tile current display windows
---

# prefix+u — Tile the visible windows on the current display

> **Languages** · [中文](tile-display-zh.md) · **English** · [日本語](tile-display-ja.md)

[← Back to settings help](../settings-help-en.md)

`prefix+u` tidies the windows that are actually visible on the **current display**: it filters candidates by exposed area, shows an OSD to pick a layout, and places the windows in that display's work area. Windows mostly buried under others stay put, and windows that are not selected are left untouched.

> Default chord: `u` · Config key: `tile_display` · Change in Settings → Hotkeys → Layout navigation

---

## Current display

Resolved once with the existing anchor rule: the focused window's display → the cursor's display → the default display. Only windows attributed to that display are tiled; windows on other displays are untouched.

---

## Candidate windows

- Same collection rules as the `prefix+s` snapshot: on Windows, visible top-level windows of the current virtual desktop (owner windows, tool windows, inner UWP windows, cloaked windows, gmux's own windows and minimized windows are excluded); on macOS the snapshot capture path (home Space, not minimized, not native fullscreen, not on another Space).
- Exposed area: the window's on-screen intersection minus occlusion by windows above it and off-screen parts, as a percentage of the window's own area. A window participates when exposed ≥ threshold; skipped windows still occlude the windows behind them.
- Threshold: `[engine] tile_display_min_visible_percent` (default 20; 0 disables the filter). Edit it under the `tile_display` row in Settings → Hotkeys.
- On Windows, higher-integrity windows (which UIPI refuses to place) are not candidates but still occlude behind windows.
- Maximized windows get no special case: they are 100% exposed and cover everything behind them, so they may be the only candidate and stay filling the work area.

---

## OSD layout chooser

When there are no candidates (n = 0) nothing happens; when n > 0 the OSD always opens (even with a single candidate):

| Candidates | Layout options |
|---|---|
| 1 | Full screen (fill the work area) |
| 2–4 | Picked from the preset table for the display's aspect ratio (each ratio has its own preset set for n=2, 3 and 4) |
| ≥ 5 | Auto grid |

For n=2–4 the options come from a preset layout table keyed by the display's aspect ratio: 9 default ratios are built in — 5:4, 4:3, 3:2, 16:10, 16:9, 21:9, 32:9, 12:5 and 43:18. When the display's ratio is not a match, the closest ratio is used as a fallback. Portrait displays are looked up by their landscape-normalized ratio and the layout is transposed (card names follow the transposed layout).

Options are sorted by "Recently used" by default (within a ratio + candidate-count group, layouts you picked move to the front, and the history is persisted); press `Tab` to switch to "Original order" (the generated table order) and press again to switch back. Toggling the sort keeps the highlight on the previously highlighted layout (or the first item if it is not in the new order).

The OSD is centered on the current display; the header shows the option count and current sort (plus `current / total` while scrolling); each option shows its name and a wireframe of the layout scaled to the work area; the current option is highlighted.

| Key | Action |
|---|---|
| `h` / `l` | Move the highlight left / right (clamped at row ends) |
| `j` / `k` | Move the highlight up / down (multi-row grid / scrolling) |
| `Tab` | Toggle the sort between "Recently used" and "Original order" |
| `Enter` | Apply the highlighted option |
| `Esc` | Cancel (about 10 s of inactivity also cancels) |
| Any other key (including digits) | Ignored and swallowed; no selection, not forwarded to the foreground app |
| Clicking another window | Cancels (picker contract) |

---

## Tiling rules

- Windows are placed in the chosen layout's cells inside the current display's work area (taskbar not covered).
- Windows are bound to cells by window identity, so clicking around does not reshuffle an already tiled set.
- Minimized / maximized windows are restored before placement.
- The tiled group is raised above ordinary windows; the original frontmost window stays on top and keeps focus.
- Other windows are not moved.

---

## Temporary layout after tiling

The result is the same kind of temporary layout as after `prefix+a` / `prefix+u` / `prefix+t`, with the same status: `prefix+q` shows region numbers, region actions (`prefix+z / g / c / x / d`) work on it, and `prefix+m` can act on it; `prefix+r` does not act on a temporary layout (explicit no-op); `prefix+f` works when candidates remain (after `prefix+a` tiled every window of the app it skips); it does not show in `prefix+w` and is not part of the `prefix+n / p` sequence (while it is current, `n` starts from the first item and `p` from the last). It is a returnable history node: entering it makes it the current scene, `prefix+l` inside it returns to the scene before it, and after leaving you can return to it with `prefix+l`, restored exactly as you left it (splits / swaps / fullscreen / selection / slot memory are kept; windows that were fullscreen are physically restored to normal rects on leaving and fullscreened again on return). Another `prefix+t / a / u` tile makes the old temporary layout the return target; it is cleaned up only when evicted from the history slots or on a reset.

---

## Platform notes and when it does nothing

- Windows: fully available.
- macOS: not enabled in this release yet (opens after the OSD panel renderer is implemented).
- When `tile_display` is omitted, the default is `u`; if `u` is already claimed by another action or binding, the default is disabled automatically. Set `tile_display = ""` (or `nochord`) to disable it explicitly.
- No qualifying window on the current display: silently skipped.

---

## Related

- [`prefix+t`](tile-recent-en.md): tile the N most recently used windows.
- [`prefix+a`](list-apps-en.md): pick an app and tile all its windows.
- [`prefix+s`](save-layout-en.md): save the current window layout as a snapshot (shares the exposed-area filter with this action).
