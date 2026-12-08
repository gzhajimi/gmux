---
title: prefix+w — List all layouts
---

# prefix+w — List layouts and pick one

> **Language** · [中文](list-layouts-zh.md) · **English** · [日本語](list-layouts-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+w` brings up a grid OSD that lays out every layout available for the current display set side by side. Browse with hjkl, press Enter to switch.

The list also includes [saved snapshots](save-layout-en.md), labelled `.s1`, `.s2`, … under the Snapshot profile, without a direct binding key. Restoring a snapshot moves matching windows without launching apps. If no window is restored successfully, the current layout stays unchanged.

> Default chord: `w` · Config key: `list_layouts` · Change in Settings → Hotkeys → Layout navigation

---

## Which display the OSD shows on

- Picked in this order: the display of the focused window → the display under the cursor → the default display.
- Default-display rules:
  1. If the currently matched display profile has "Treat the first display as the default" ticked, use the first display in that profile's list.
  2. Otherwise use the OS primary display.
- The OSD auto-closes after 30 seconds by default (change at Hotkeys → Advanced → LAYOUT LIST OSD limit).

---

## Browsing: hjkl moves the cursor

After the OSD appears, use vim-style hjkl to move within the grid:

| Key | Action |
|---|---|
| `h` | Cursor left |
| `l` | Cursor right |
| `k` | Cursor up |
| `j` | Cursor down |
| `Space` | Toggle the detail view (see below) |
| `Tab` | Toggle most recently used / original order |
| `d` | Delete the in-memory snapshot under the cursor; configured layouts are kept and the OSD stays open (typed as text during search) |
| `Enter` | Fire the layout under the cursor |
| `Esc` | Cancel, close the OSD |
| `/` | Enter search mode (filter the list by typing) |
| **Mouse left/middle/right click** anywhere on screen | Cancel, close the OSD (the click is **not** swallowed; it still reaches the window underneath) |

Each press of hjkl or Space **resets the 30-second countdown**; Enter or Esc closes immediately.

---

## Detail view (Space toggles it)

By default each layout thumbnail shows only "binding description + display count". For overly complex layouts (multi-display + many apps), the thumbnail can't fit everything:

- **Auto detail**: when the cursor lands on such an "overflow" layout, a strip below automatically expands to show the full app list.
- **Manual toggle**: press `Space` to flip between "follow auto" and "force the inverse". That is:
  - Default not overflowed → manual Space forces it to expand.
  - Default auto-expanded → manual Space forces it to collapse.
- Moving the cursor to another layout returns to that layout's "auto detail" state (the manual flip is reset).

---

## Search mode (`/` enters it)

Press `/` while browsing to start filtering the list by typing:

- Type letters, digits, or punctuation to build a query; the grid narrows to matching layouts as you type.
- `Backspace` deletes the last character.
- `Enter` commits the filter and returns to grid browsing on the filtered list (no-op if nothing matches — it stays in search mode).
- `Esc` discards the query and returns to the full list.

---

## Confirm and cancel

- `Enter`: fire the layout under the cursor; OSD closes. That layout becomes the new "current layout".
- `Esc`: cancel; OSD closes; no layout switch.
- Mouse click: **equivalent to Esc**. The click is not swallowed and lands on the window underneath as usual (so the workflow doesn't get interrupted by a stray click).
- Wait 30 seconds (default): auto-cancel.

---

## Layouts that won't appear

The OSD lists **configured layouts whose variants match the current display set, plus in-memory snapshots**. The following configured bindings **will not appear**:

- No variant matches the currently connected physical displays.
- Configured bindings locked under Free (10th onward in config order). Snapshots do not count against this limit.

If neither configured layouts nor snapshots are available:

- The OSD doesn't appear (only a log entry is written).

---

## OSD ordering

The default is most recently used first, including recently applied or newly saved snapshots. Press `Tab` for original order: configured layouts in left-column order, followed by snapshots in creation order. Press `Tab` again to return to recent order. This does not change the `prefix+n/p` cycle.

---

## Relationship to other actions

- A layout fired via `prefix+w → Enter` is equivalent to a direct `prefix+<key>` trigger: it is recorded in the `last_layout` history and can be jumped back to with `prefix+l`.
- Cancellation (Esc / mouse / timeout) does not record into history.
- Display hot-plug, work-area changes, config reloads, or a tier flip cancel the OSD immediately.

---

## Timing parameters

| Parameter | Default | Settings location |
|---|---|---|
| OSD auto-close time | `30000 ms` | Hotkeys → Advanced → LAYOUT LIST OSD limit (`layout_list_timeout_ms`) |
