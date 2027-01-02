---
title: prefix+f — Pick a region window
---

# prefix+f — Pick an app's window for a region (grid / sequential)

> **Language** · [中文](cycle-region-zh.md) · **English** · [日本語](cycle-region-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+f` brings one of the selected region's current app's windows into that region. The default is **grid mode**: a thumbnail grid pops up for you to pick from; set **sequential mode** to keep the press-to-cycle "next window" behavior.

> **Snapshot scenes:** this action works on a snapshot scene that has a live layout — candidates are the target region app's current windows minus windows already placed in other regions; cycling only changes the live layout, and `prefix+r` resets back to the snapshot archive. Without a live layout it is skipped silently. Temporary tile scenes work the same way (after `prefix+a` has tiled every window of the app there are no leftover candidates, so it skips silently). See [Save a snapshot](save-layout-en.md).

> Default chord: `f` · Config key: `cycle_region` · Change in Settings → Hotkey → Region operations

---

## The two modes

`[hotkey] cycle_region_mode` chooses how `prefix+f` and the `prefix+q` one-shot path (select a region and run `f` in one chord) behave; the default is `"grid"`:

- **`grid` (default)**: pops up a thumbnail grid on the target region's display; pick with `hjkl` and confirm with `Enter` — see "Grid mode".
- **`sequential`**: each `prefix+f` press rotates to the next candidate window, keeping the original press-to-cycle behavior; the "Typical scenario", "Trigger flow", and "Cycle session lifetime" sections below, and steps 6–7 of "How candidate windows are picked", describe this mode.

Settings location: the `cycle_region` row in Settings → Hotkeys → Region operations has a "Window picker mode" dropdown ("Grid" / "Sequential"); the `cycle_timeout_ms` field only appears in sequential mode.

---

## Grid mode

After triggering, a panel opens centered in the work area of **the display the target region is on**, with width and height each 75% of that work area, using the same panel and grid rules as the `prefix+w` layout list (FitAll / Scroll, one-step non-wrapping hjkl movement, etc.); the header shows the app name, the target region, and the candidate count.

```
1. (optional) press prefix+q N    select region N; if you skip, region 0 is the default
2.            press prefix+f      open the grid panel on the target region's display
3.   hjkl moves the cursor, Enter selects, Esc cancels
```

- Each cell shows a screenshot thumbnail of that window: capture starts asynchronously when the panel opens, so cells first show a placeholder card and fill in with thumbnails once the capture batch completes.
- While capturing, when capture fails or hits the per-window timeout (500 ms), for minimized windows, for blank/black captures, and (on macOS) without Screen Recording permission, the cell keeps its placeholder card: the app icon + "No preview" + the window title (the app name when the title is empty).
- If the region's current occupant window (the window in slot memory, falling back to the live leaf's window) is in the candidate list, its cell shows a gold "Current" badge and the cursor starts on it; when it is not in the candidate list there is no badge and the cursor starts on the first cell.

| Key | Action |
|---|---|
| `h` / `j` / `k` / `l` | Move the red-frame cursor; the same fixed-column, non-wrapping one-step grid movement as `prefix+w` |
| `Enter` | Select the window under the cursor: place and activate it by the same rules as sequential mode (restore minimized, temporary-fullscreen / native-maximize flags, write the slot, activate) |
| `Esc` | Cancel and close the panel |
| Mouse left/middle/right click | Cancel and close the panel; the click is not swallowed and still reaches the window underneath |
| Any other key | Swallowed; changes no state and does not reset the countdown |

- Canceling (`Esc`, mouse click, timeout) writes no slot and moves no window. If the window under the cursor at `Enter` is already the region's current occupant, it is re-placed and activated.
- A failed placement commits no new slot and keeps the old slot.
- The session length is governed by the "LAYOUT LIST OSD duration" (`layout_list_timeout_ms`, default 30000 ms), with the same effective range as `prefix+w`: settings floor 2000 ms, runtime floor 500 ms, macOS cap 10000 ms. Recognized non-terminal keys such as moving the cursor reset the full countdown; a timeout is treated as cancel. `cycle_timeout_ms` does not apply to grid mode.
- Candidate filtering and MRU ordering are shared with sequential mode (see steps 1–5 of "How candidate windows are picked"); the candidate-count guard is the same too: fewer than 2 candidates is a silent no-op on Windows; on macOS the "sole candidate differs from the remembered window" exception opens a 1-cell grid in grid mode.

---

## Typical scenario (sequential mode)

The layout puts Chrome in region 0, but you have 5 Chrome windows open. The first time the layout fires, it places the 1st Chrome window into region 0; to see the 2nd or 3rd window, press `prefix+f` repeatedly. Each press cycles to the next window and eventually wraps back to the start.

---

## Trigger flow (sequential mode)

```
1. (optional) press prefix+q N    select region N; if you skip, region 0 is the default
2.            press prefix+f      the next window is moved into the region and activated
3.        press prefix+f again    the next-next window …
```

> One-shot: `prefix+q` → `f` → `digit` selects that region and runs this action immediately (see [prefix+q](show-regions-en.md)).

---

## How candidate windows are picked

Both modes share the same candidates and MRU ordering (steps 1–5); steps 6–7 apply only to sequential-mode cycling. The engine builds the candidate list in this order:

1. Locates the target region's app (the live layout's visible leaf first, falling back to the compiled region) and confirms the target display exists.
2. After the target region, app, and display-topology checks pass, macOS settles all displays back to their respective home desktops (displays already home are skipped; in shared-Spaces mode the group is switched once); if settling fails, it shows the home-desktop failure toast and aborts before window discovery (no region-warning OSD). Windows has no such step.
3. Collects the app's currently available windows:
   - Windows: windows returned by `find_windows_for_app`.
   - macOS: the enumerated windows must be on displays settled to their home desktop (candidates must be on home desktops); windows on other Spaces or in a native-fullscreen Space do not participate.
4. Excludes windows occupied by other regions (windows assigned to other regions in the current binding; on macOS, live leaf windows of other regions are excluded as well).
5. Merges with MRU order: known candidates come first in MRU order, unknown ones follow in discovery order, and duplicates are removed.
6. (Sequential mode only) A new session starts at the list head; if the list has more than 1 entry and the head is the current window, it skips the head and starts at entry 2.
7. (Sequential mode only) Later `f` presses walk forward through the list, wrapping at the end.

> How the current window is chosen: in **sequential mode**, on Windows, slot memory is used (the remembered window if it is still in the list, otherwise the list head; this choice is written back into slot memory); on macOS, the window remembered by slot memory or the live leaf is preferred, falling back to the merged list head when it is not in the list. In **grid mode**, the region's current occupant is the slot-memory window, falling back to the live-leaf window; it only drives the gold "Current" badge and the initial cursor (no badge when it is not among the candidates, cursor on the first cell), and opening the panel does not write back to slot memory.
>
> Candidate count: on Windows, fewer than 2 candidates is a silent no-op. The one macOS exception is a list of exactly 1 candidate, with a currently remembered window (from slot memory / the live leaf), and that candidate differs from it — sequential mode still moves that sole candidate into the region, and grid mode opens a 1-cell grid. Otherwise it is silent too.

---

## Cycle session lifetime (sequential mode)

The interval between `f` presses is bounded by the **cycle timeout** (default `cycle_timeout_ms = 3000 ms`):

- Only an interval **strictly shorter than** the timeout (default 3 seconds) counts as the same cycle session; the cursor keeps advancing.
- An interval at or above the timeout → start a fresh session and pick the first window by the new-session rules.
- A session is tied to `(binding, region)` and only the most recent one is kept globally; pressing `f` in another binding or region, once it enters session evaluation, replaces the session if that press successfully starts/advances it, discards it even when candidates are insufficient and the press silently returns, and restores the previous session if placement fails. Once replaced or discarded, returning to the original binding does not resume the old cursor (a new session is decided on the spot).

Platform differences:

- **Windows**: within a session, the candidate list captured at session start is reused; only a dead window at the cursor clears the session and makes this press a no-op. Closing another candidate does not clear the session immediately; it stays until the cursor reaches a dead window (clearing the session and making that press a no-op) or the session expires and candidates are recomputed.
- **macOS**: candidates are recomputed on every press, and every window in the session must still be in the current candidates; if all remain, the old list is still used and only the cursor advances (new candidates join only when a new session starts); if any old window disappears, the press is handled as a new session (using the latest candidates, and it may still switch to a new candidate on that press).

Switching to another ordinary layout or binding does **not** proactively clear the session; however, if `f` was successfully pressed to advance a cycle in another binding or region while away, the session has been replaced and returning starts fresh (a silent attempt with too few candidates also discards the old session; a failed placement restores the previous session). Sessions are also cleared or invalidated by these events:

- `prefix+r` (restore); in a temporary tile scene restore itself is skipped, but leaving a temporary scene also clears the session.
- Display swap (`prefix+m` or a profile's `quick_swap`) completing (in a snapshot scene, if no windows were rewritten and the snapshot was not resubmitted, the session is not cleared).
- Replacing a region's window (replace), or pruning/cleanup invalidating a region id.
- Switching to/submitting a snapshot, snapshot delete, config reload, recompile triggered by a license tier change, and display topology re-detection.

> When placement fails (for example, macOS topology changed, the candidate belongs to another region, or the layout write did not settle): the new slot is not committed and the cursor does not advance; any previous session is restored. Only a successful placement (including a Constrained result where the app enforced a size) updates the slot and advances the session.

---

## Fullscreen / native maximize handling

Grid-mode `Enter` confirmation and sequential-mode switching share the same placement rules:

- If the current region has the `prefix+z` temporary-fullscreen flag (keyed by `(binding, variant, region)`): the flag is kept while cycling, and the new window is placed at whole-display work-area size:
  - Windows: uses `restore_if_needed` + `move_window` to place it at `display.work_area` (a normal-state window filling the work area — it does **not** call `SW_MAXIMIZE`), then activates it.
  - macOS: uses the fullscreen-override "restore then maximize" plan, ending in `place_maximized`, which moves the window to that display's visible work area without entering native fullscreen.
- Without the temporary-fullscreen flag, native-maximize behavior differs by platform:
  - Windows: if the target region's `is_native_maximize` is true, uses `place_maximized` (internally `maximize_native` / `SW_MAXIMIZE`; across displays it first moves the window to the target display's work area, then maximizes); otherwise an ordinary `move_window`.
  - macOS: does not use the configured `is_native_maximize` directly; instead checks whether the live layout has exactly one visible leaf on the target display and its width and height both cover at least 95% of the work area. If so, it uses the maximize plan (`place_maximized`, moving to the visible work area); otherwise an ordinary move to the region rectangle. macOS cycling never routes through the system native-fullscreen chain.
- Placement outcome: on Windows it returns Placed and activates either way; on macOS it first attempts a placement (a silent write for visible windows), activates and retries once if it returns NeedsActivation, and if activation is still needed it reports `Unreachable` and shows a region warning; restore failures show the corresponding region warning, and lost access shows an `ax_permission_lost` toast. A failed placement commits no slot (and in sequential mode does not advance the session).

---

## The selection sticks

`prefix+f` uses selected_region as its target region; without a selection, region 0 is the default. Once you select region N via `prefix+q N`, subsequent `f / z / g / c / x` presses all act on region N — **you don't have to re-select each time**.

Selection is remembered per binding (storing `(binding, variant, region_id)`): after switching to another binding, the original binding's selection is only hidden and can be restored when you switch back. Selection is not updated only by `q`: left-clicking a layout window silently selects its region (matching a visible leaf window; for the same window the lowest leaf id wins), split selects the child region holding the new window, and replace selects the replaced region. Switching to a snapshot scene only makes the previous layout's selection temporarily unreadable (it is restored when switching back), and a snapshot scene keeps its own selection under `#sN`; deleting a snapshot clears the selection for that snapshot binding. Restore on an ordinary layout or snapshot clears the current scene's selection (restore is skipped in a temporary scene); config reload, tier recompile, and display topology re-detection clear all selections; dead-region cleanup clears the matching selection; cleaning up a temporary scene (evicted from the history slots or on a reset) clears that temporary scene's own selection; leaving only suspends it and its selection is kept, restored when `prefix+l` returns to it.

---

## Rejection conditions

Unless noted, the conditions below are the same for grid mode and sequential mode.

| Situation | Behavior |
|---|---|
| Current scene is a snapshot without a live layout | Silent (log only) |
| Current scene is a temporary tile scene with no leftover candidates (e.g. `prefix+a` already tiled all of the app's windows) or an unresolvable region app | Silent skip |
| A macOS tile job is running | Silent skip (all region actions are gated) |
| No layout currently available / current scene has no compiled binding | Silent |
| Target region is found in neither the live layout nor the compiled regions | Silent |
| Target display does not exist, or on macOS the layout does not match the current display topology | Silent |
| On macOS not every display could be settled to its home desktop (missing or disabled "Switch to Desktop N" shortcut, unavailable desktop, or topology mismatch) | Shows the home-desktop failure toast ("Desktop {n} shortcut required" when the shortcut is missing or disabled, otherwise "Cannot return to the target display’s desktop"); aborts this action without cycling and without a region warning OSD |
| The region's app is not in `[apps]` | Returns an error; the caller only logs it and shows no UI message |
| No claimable candidate windows | Silent |
| Not enough candidates (Windows: <2; macOS: <2 and not the "sole candidate differs from the remembered window" case) | Silent |
| The window the cursor points at is dead (sequential mode only) | Clear the session; this press is a no-op |
| At grid confirmation the window is gone, or on macOS the topology changed (grid mode only) | Silently drop this confirmation; write no slot |
| Placement fails (macOS topology change, candidate belongs to another region, restore/write failure) | Commits no new slot; sequential mode also does not advance the cursor and keeps the previous session; shows a region warning OSD when applicable |

> The macOS sole-candidate exception (exactly 1 candidate, a currently remembered window, and the candidate differs from it) is not "not enough candidates": sequential mode moves that candidate in, and grid mode opens a 1-cell grid.

---

## Timing parameters

| Parameter | Default | Settings location |
|---|---|---|
| Sequential mode: max interval within one session | `3000 ms` | Settings → Hotkeys → Region operations → `cycle_region` row → Window cycle timeout (`cycle_timeout_ms`, shown in sequential mode only; minimum 500 ms in Settings) |
| Grid mode: panel auto-close time | `30000 ms` | Settings → Hotkeys → Advanced → `LAYOUT LIST OSD duration` (`layout_list_timeout_ms`, shared with `prefix+w` / `prefix+a`; settings floor 2000 ms, runtime floor 500 ms, macOS cap 10000 ms) |

The sequential-mode timeout comparison is strict: the interval between presses must be less than this value to stay in the same session; an interval equal to or greater than it starts a new session. The grid panel auto-closes after the effective `layout_list_timeout_ms`, and a timeout is treated as cancel.
