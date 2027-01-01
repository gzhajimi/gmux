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
| 2–4 | Auto grid / Columns / Rows, identical rect sequences merged (e.g. on 16:9, n=2, 3 shows "Auto grid" and "Rows"; n=4 shows "2×2", "4 columns", "4 rows") |
| ≥ 5 | Auto grid |

> Options for n=2–4 are placeholders for now; later they will be customized by the display's aspect ratio.

The OSD is centered on the current display; each option shows its name and a wireframe of the layout scaled to the work area; the current option is highlighted.

| Key | Action |
|---|---|
| `h` / `l` | Move the highlight between options (clamped at the ends) |
| `j` / `k` | No-op on the single-row cards |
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

The result is the same kind of temporary layout as after `prefix+a` / `prefix+t`, with the same status: `prefix+q` shows region numbers, region actions (`prefix+z / g / c / x / d`) work on it, and `prefix+m` can act on it; it does not show in `prefix+w` and is replaced/cleared by another `prefix+t / a / u` or a real layout.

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
