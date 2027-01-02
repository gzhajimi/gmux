---
title: prefix+o — Open window (app picker)
---

# prefix+o — Open a window from the app picker and place it on the target monitor

> **Language** · [中文](open-window-zh.md) · **English** · [日本語](open-window-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+o` opens the same app picker as [`prefix+c`](split-region-en.md), then places the chosen app's window on the **target monitor** (by default the display next to the picker's display; you can target one explicitly with the `prefix+m+digit+o` sequence described below) at a configurable size, centered. Unlike `prefix+c`, it does **not** create or occupy a region — the placed window is not tracked by restore, cycle, focus, or swap operations.

> **Snapshot scenes:** region actions are available when a snapshot scene has a live layout (see [Save a snapshot](save-layout-en.md)); `prefix+o` still opens the picker and places a window, and the temp layer can put that window away with `prefix+d` / `prefix+x` (while the stack is non-empty, `d` / `x` act on the temp window first).

> Default chord: `o` · Config key: `open_window` · Size setting: `[hotkey].open_window_percent` (50–100, default 75) · Change the chord in Settings → Hotkeys → Action chords → Region operations; change the size in Settings → Hotkeys → Advanced

---

## Trigger flow

```
1. press prefix+o              the app picker overlay appears on the target display
2. type a keyword / press [digit]   filter or pick an app (Tab does nothing in this picker)
3. press Enter / digit / Shift+digit / Esc
4. the chosen app's window is acquired and placed on the target display
```

**Selection** (shares the same picker as `prefix+c`; there is no split / replace mode here, so the panel shows no mode label):

- Printable input filters live: case-insensitive contiguous substring match on the app key or display name; names containing Chinese also match contiguous full-pinyin and pinyin-initial substrings. Windows accepts letters, space, and most US punctuation (except `/`); macOS accepts only letters `a`–`z`, and other unlisted keys cancel the picker.
- Digits `0`–`9` are assigned by the engine to the leading `[d]` dynamically for the current query (not fixed to list position N): if the app key or display name has digit `d` immediately after the current query (first character when the query is empty), the app belongs to digit group `d`; group of 1 app → pressing `d` picks it directly, multiple → pressing `d` appends the digit to the query to keep filtering, empty → ignored and the timeout resets. Apps not in any digit group take the remaining free digits in list order; once all 10 digits are used, the remaining items have no digit prefix. The panel shows at most the first 10 rows, with a remaining-count hint beyond that.
- Unshifted digits / `Enter`: `Enter` picks the first item in the visible list. `Shift + digit` force-launches a new window only for items directly selected by a leading `[d]` (for filter-extending or invalid digits it behaves like the unshifted digit); `Shift + Enter` force-launches a new window only on Windows, and on macOS behaves like `Enter`. `Backspace` deletes the last character; `Esc` cancels and closes.
- `Tab` does nothing in the `prefix+o` picker (ignored); `split_default_mode` does not affect this picker.
- Mouse clicks never select a row: on Windows the overlay is click-through to the window below and does not close the picker; on macOS a click cancels the picker.
- Each row shows the app icon + name; apps with open windows show a window-count badge (`N win`), and rows with zero windows are greyed out; with no matches it shows "No match — Esc to cancel"; the title row shows the total count or `› query_   hits/total`.
- The picker timeout follows `[hotkey].picker_timeout_ms` (default 10000 ms, minimum 500 ms, macOS maximum 10000 ms); key reset and termination rules are the same as `prefix+c`.
- Pressing `Enter` with no matches and a non-empty query: closes the picker and shows `split_no_match` (with the query), clears the query, and places no window.

---

## Window placement

The **panel display** is chosen when the picker opens; the **placement display** is chosen at commit:

- **Panel display**: use the sticky target when one is valid (see below); otherwise the focused window's display → the cursor's display → the default display (the first display of a profile in the config with `first_as_default` ticked and an exact match, otherwise the primary display; on the Free tier only the first single-display profile participates). The panel is centered in the work area of that display as an OSD overlay; moving focus or the mouse during selection does not change the panel display.
- **Default placement display**: without a sticky target, take a **neighbour display** of the panel display. Partition other displays by the direction of their **center** relative to the panel display's center into right → up → left → down sectors, and take the nearest rectangle gap within the first sector that has any display (ties go to the lower index); mirrored displays with identical centers are skipped. With a single display or no other display, the window stays on the panel display.
- **Sticky target**: after `prefix+m` → display digit → `o` (see [prefix+m — Swap displays](swap-displays-en.md)), that display is set as the sticky target and the picker opens; from then on both the **panel display and the placement display are exactly that display** (the neighbour rule is bypassed). An invalid display digit shows `open_no_display`, does not open the picker, and does not overwrite an existing sticky target. The sticky target is lost on restart and cleared on display re-enumeration (hot-plug, work-area change, or manual re-detect); config reload and an out-of-range `prefix+m+digit+o` do not clear it; a later valid `prefix+m+digit+o` overwrites it with the new target.
- **Size**: controlled by `[hotkey].open_window_percent` (default 75), as a percentage of the placement display's work area width and height, clamped at runtime to 50–100: `100` = fill the work area; `50` = half the work area in width and height; the Settings page accepts only whole numbers from 50 to 100.
- **Position**: centered in the placement display's work area.
- No region is created. The window does not join the layout and is not tracked by binding/region slot memory.

---

## Reuse-then-spawn behavior

The engine first computes the windows occupied by the current scene (live layout: windows of all visible leaf regions; snapshot scene: windows claimed by the snapshot plus the windows bound to live-layout leaves — including windows brought in by adjustments such as split), then looks among the app's other windows for a **free window** in MRU order:

| App window state | What happens |
|---|---|
| A free (not occupied by the layout / snapshot scene's live layout) window exists | Take the most recently used one by MRU, move it to the placement display, and center it at the above size |
| No free window, but the app is running | Launch a new instance, wait for and locate the new window, then place it |
| App is not running | Launch the app, wait for and locate the new window, then place it |
| Shifted direct pick (leading `[d]` with `Shift + digit`; on Windows also `Shift + Enter`) | Skip reuse; always launch a new instance |
| Launch fails, is blocked by the system, or the new-window wait times out | Silently abandoned (logged only): no placement, no layout change, no temp-stack entry |

- The engine **never closes** existing windows to satisfy this action (non-destructive), and never pulls windows occupied by the layout / snapshot scene's live layout as free windows; with no free window it only tries a new launch and gives up if that fails.
- After a window is acquired, placement follows "restore if needed → move to the computed rectangle → activate". Recording the temp-stack entry prefers the window rectangle read back after placement, falling back to the requested rectangle when unreadable.

---

## Putting the opened window away (prefix+d / prefix+x)

Every time `prefix+o` acquires and places a window, the engine records the window in a **temp layer** (a stack of opened windows), so you can put it away without reaching for the mouse (a failed launch / commit that acquired no window leaves the stack untouched):

| Key | Behavior |
|---|---|
| `prefix+d` | Minimizes the top window (does not collapse any region) |
| `prefix+x` | Closes the top window (follows the platform close flow, like the region version) |

- **Last in, first out**: when you open several windows in a row, the newest one is put away first. Re-opening the same window only updates its entry and moves it to the top instead of stacking it twice.
- **Takes priority over region actions**: while the temp layer is non-empty, `d` / `x` act only on the top entry and **consume the press**; they never fall through to the selected region, snapshot, or region cleanup, whatever the outcome. Normal region behavior resumes once the stack is empty (region `d` / `x` act on the snapshot scene's live layout when one exists and do nothing when there is none).
- **Not cleared by idling or picker interactions**: switching apps, clicking, typing, idling, picker keys, Esc / timeout all leave the temp layer intact; pressing `prefix+o` again adds to it. Clearing happens when an action chord other than `prefix+o` / `prefix+d` / `prefix+x` fires (such as `prefix+r`, `prefix+q`, `prefix+c`, `prefix+m`, `prefix+w`, etc.) or any layout binding fires: the whole stack is cleared before the action / binding executes (even if the layout binding is locked and skipped on the Free tier, it is still cleared first).
- **Changed windows are skipped**: if the top window was moved, resized, minimized, or maximized after it opened, or its current geometry cannot be read, `d` / `x` leave it alone, show the "Temporary window changed" toast (`open_temp_stale`), and remove that entry from the temp layer. The tolerance is 8 pixels each for x, y, width, and height: if any value of the current rectangle differs from the recorded rectangle (preferring the read-back value after placement) by more than 8 pixels, it counts as changed. That press is consumed and does not fall through to a region.
- **Closed windows**: an entry whose window no longer exists is removed silently (debug log only) with no toast; the press is still consumed.
- **Access lost (macOS only)**: if Accessibility permission was revoked, gmux shows the "Accessibility permission was revoked" toast (`ax_permission_lost`) and keeps the entry, still consuming the press; you can retry after re-granting it. Windows has no such window-access-lost state.

---

## What is NOT affected

`prefix+o` does **not** interact with layout-aware operations:

- `prefix+r` (restore) — does not restore or move the opened window
- `prefix+f` (cycle_region) — does not cycle through it
- `prefix+g` (focus_region) — does not focus it
- `prefix+m` (swap_displays) — does not move it
- Region slot memory — the window is not tracked per region

`prefix+r`, `prefix+f`, `prefix+g`, and `prefix+m` all clear the temp stack when they fire (see above), but they do not move or operate on opened temp windows.

Re-pressing `prefix+o` simply reopens the picker; previously placed windows are left as-is. But if you pick the same window again, the reuse rules re-place it on the new placement display and update its temp-stack entry.

---

## Difference from prefix+c (split_region)

Both actions open the same app picker. The difference is the picker mode and what happens after you choose an app:

| | `prefix+o` open_window | `prefix+c` split_region |
|---|---|---|
| Picker mode | No split / replace mode; `Tab` does nothing | Default split or replace (`split_default_mode`); `Tab` toggles temporarily; a too-small region is locked to replace |
| Creates / modifies a region | No | Yes (splits the selected region, or replaces its window in place) |
| Display | Placement display (the panel display's neighbour by default; `prefix+m+digit+o` targets one explicitly) | The selected region's display |
| Size | `open_window_percent` (50–100 %, centered) | Split: halves along the longer dimension; replace: keeps the original region rectangle (stays fullscreen placement if the region was fullscreen) |
| Tracked by restore/cycle/focus | No | Yes |
| Affects layout | No | Yes (live layout change, not written to TOML) |
| Temp layer | Pushed after a window is acquired and placed; put away with `prefix+d` / `prefix+x` | No |

---

## Rejection conditions

| Situation | Behavior |
|---|---|
| Picker cancelled by Esc / timeout / macOS click | Silently closed; no window moved or launched, temp stack unchanged |
| No apps configured | Picker does not open; shows `split_no_apps` (when silent toasts are enabled) |
| Pressed Enter with no matches after filtering | Closes the picker, shows `split_no_match` (with the query), clears the query; no window placed |
| Invalid display digit in `prefix+m+digit+o` | Shows `open_no_display` (when silent toasts are enabled); does not open the picker or change the sticky target |
| No usable display / app not in config | Silently abandoned (log only) |
| Launch fails, blocked by the system, or new-window wait times out | Silently abandoned (log only); no placement, no temp-stack entry |

---

## Configuration

Edit `config.toml` to change the chord, placement size, or picker timeout:

```toml
[hotkey]
open_window_percent = 80   # 50–100; default 75 (100 = fill work area; clamped to 50–100 at runtime)
picker_timeout_ms = 10000  # picker timeout; default 10000 (minimum 500, macOS maximum 10000)

[actions]
open_window = "o"          # default; set to "" to disable
```

You can also adjust it in Settings → Hotkeys → Advanced under "Open size (target display)": a numeric text input with a `%` suffix that accepts only whole numbers from 50 to 100, not a slider.
