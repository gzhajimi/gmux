---
title: prefix+o — Open window (app picker)
---

# prefix+o — Open a window from the app picker and place it on the target monitor

> **Language** · [中文](open-window-zh.md) · **English** · [日本語](open-window-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+o` opens the same app picker as [`prefix+c`](split-region-en.md), then places the chosen app's window on the **target monitor** (by default the display next to the picker's display; you can target one explicitly with the `prefix+m+digit+o` sequence described below) at a configurable size, centered. Unlike `prefix+c`, it does **not** create or occupy a region — the placed window is not tracked by restore, cycle, focus, or swap operations.

> **Snapshot scenes:** a snapshot has no editable regions, so region actions do nothing; `prefix+o` still opens the picker and places a window, and the temp layer can put that window away with `prefix+d` / `prefix+x`. See [Save a snapshot](save-layout-en.md).

> Default chord: `o` · Config key: `open_window` · Size setting: `[hotkey].open_window_percent` (50–100, default 75) · Change chord in Settings → Hotkeys → Region operations

---

## Trigger flow

```
1. press prefix+o          the app picker overlay appears
2. type to filter           narrow the app list by name
3. press Enter (or click)   the chosen app's window is placed on the target monitor
```

---

## Window placement

The app picker appears on the display currently in use; after you choose an app, its window is placed on the **target display** and centered:

- **Default target**: the display **next to the picker's display**. gmux scans counter-clockwise starting at 3 o'clock (right → up → left → down) and takes the nearest display in the first direction that has one; with a single display (or no other display) the window stays on the picker's display.
- **Picker display**: same rule as `prefix+w` — display with the focused window → display under the cursor → configured default display.
- **Override**: run `prefix+m` → display digit → `o` (see [prefix+m — Swap displays](swap-displays-en.md)) to set a sticky target. From then on, both the picker and the window open **exactly on that display** (the neighbour rule does not apply). The override is cleared on restart, display hot-plug / re-enumeration, or the next `prefix+m+digit+o` sequence.
- **Size**: controlled by `[hotkey].open_window_percent` (50–100). `100` = fill the entire work area of the target display; `50` = half the work area.
- **Position**: centered on the target display's work area.
- No region is created. The window does not participate in the layout and is not remembered by binding/region slot memory.

---

## Reuse-then-spawn behavior

Before launching a new instance, the engine looks for a **free window** of the chosen app — one that is not already placed in the current layout:

| App window state | What happens |
|---|---|
| A free (unplaced) window exists | That window is moved to the target display (the picker display's neighbour) and sized/centered |
| No free window; app is running | A new instance is launched, then placed |
| App is not running | App is launched, then placed |

The engine **never closes** an existing window to satisfy this action (non-destructive).

---

## Putting the opened window away (prefix+d / prefix+x)

Every successful `prefix+o` placement records the window in a **temp layer** (a stack of opened windows), so you can put it away without reaching for the mouse:

| Key | Behavior |
|---|---|
| `prefix+d` | Minimizes the top window (does not collapse a region) |
| `prefix+x` | Closes the top window (follows the app's close flow, like the region version) |

- **Last in, first out**: when you open several windows in a row, the newest one is put away first.
- **Takes priority over region actions**: while the temp layer is non-empty, `d` / `x` act only on the top entry and never fall through to the selected region; normal region behavior resumes once the stack is empty.
- **No idle expiry**: switching apps, clicking, typing, idling, and dismissing the picker (Esc) leave the temp layer intact. Any gmux shortcut other than `prefix+o` / `prefix+d` / `prefix+x` (for example `prefix+r`, `prefix+q`, `prefix+c`, or a layout binding) clears the whole stack; pressing `prefix+o` again adds to it. Re-opening the same window moves its entry to the top instead of stacking it twice.
- **Changed windows are skipped**: if the top window was moved, resized, minimized, or maximized after it opened, `d` / `x` leave it alone, show the "Temporary window changed" toast, and drop that entry; that press is used up and does not fall through to the region.
- **Closed windows are dropped silently**: an entry whose window no longer exists is removed with no toast.
- **Access lost (macOS only)**: if Accessibility permission was revoked, gmux shows the "Accessibility permission was revoked" toast and keeps the entry, so you can retry after re-granting it.

---

## What is NOT affected

`prefix+o` does **not** interact with layout-aware operations:

- `prefix+r` (restore) — does not restore or move the opened window
- `prefix+f` (cycle_region) — does not cycle through it
- `prefix+g` (focus_region) — does not target it
- `prefix+m` (swap_displays) — does not move it
- Region slot memory — the window is not tracked per region

Re-pressing `prefix+o` simply reopens the picker; the previously placed window is left as-is.

---

## Difference from prefix+c (split_region)

Both actions open the same app picker. The difference is what happens after you choose an app:

| | `prefix+o` open_window | `prefix+c` split_region |
|---|---|---|
| Creates a region | No | Yes (splits selected region) |
| Monitor | Target display (the picker display's neighbour by default; `prefix+m+digit+o` targets one explicitly) | Selected region's monitor |
| Size | `open_window_percent` (50–100 %) | Determined by the split layout |
| Tracked by restore/cycle/focus | No | Yes |
| Affects layout | No | Yes |

---

## Rejection conditions

| Situation | Behavior |
|---|---|
| Picker dismissed (Esc / no selection) | Silent; no window is moved or launched |
| App definition has no `exe` and is not running | Silent; picker closes normally |

---

## Configuration

Add to your `config.toml` to change the chord or placement size:

```toml
[hotkey]
open_window_percent = 80   # 50–100; default 75 (100 = fill work area)

[actions]
open_window = "o"          # default; set to "" to disable
```

Change in Settings → Hotkeys → Advanced → "Open size" slider.
