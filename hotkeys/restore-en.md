---
title: prefix+r — Re-apply current layout
---

# prefix+r — Re-run the current layout

> **Language** · [中文](restore-zh.md) · **English** · [日本語](restore-ja.md)

[← Back to Settings Help](../settings-help-en.md)

For a configured layout, `prefix+r` **re-runs the current binding through the normal placement path**: every region is re-placed, missing apps may be launched, the current binding's temporary fullscreen flags are cleared, its live layout (including live splits) is discarded, and the current scene's remembered region selection is cleared.

When the current scene is a [snapshot](save-layout-en.md), `prefix+r` is symmetric with a configured layout: it clears the current snapshot scene's selection, the current binding's fullscreen flags, and its live layout (including live split/swap/empty-slot adjustments), then re-matches and places windows against the saved snapshot (rebuilding the live layout); it only moves windows it can still match, never launches missing apps, applies the snapshot's display, geometry, and stacking rules, and does not modify the snapshot store. It only clears the current `#sN` binding's flags and live layout, leaving other bindings and other snapshots untouched. Temporary scenes created by `prefix+a` app tiling, `prefix+u` display tiling, or `prefix+t` tile-recent are neither configured layouts nor snapshots; `prefix+r` logs and skips them.

On dispatch, `prefix+r` first clears the entire `prefix+o` temp-open layer (the windows themselves are not moved or closed), before any skip or rejection check below.

> Default chord: `r` · Config key: `restore` · Change in Settings → Hotkeys → Layout navigation

---

## Most common scenarios

- You manually dragged some window and want it snapped back into place.
- You experimented with `prefix+c` split or `prefix+z` fullscreen and want the "clean" initial state back.
- Some app starts slowly and wasn't around when you first triggered the layout → after it finishes launching, `prefix+r` places it per the variant. This applies to configured layouts only; snapshot restore never launches missing apps.
- A multi-window app (e.g. four Chrome windows) ended up with the wrong instances placed. `prefix+r` does **not** clear slot memory or let MRU pick from scratch: each slot keeps its remembered window if it is still an eligible candidate, otherwise takes the first eligible window in MRU order. Repeated `prefix+r` presses do not rotate the candidate selection.

---

## Trigger flow

Press `prefix+r` directly; no region selection or second key is required. The steps run in this order:

1. **Clear the temp-open layer**: the whole `prefix+o` temp-open layer is cleared on dispatch, even if the restore is later skipped or rejected.
2. **Early skips (no reset is performed)**:
   - **macOS**: if a tile job is still in flight, the action is skipped with a debug log.
   - If a temporary scene from `prefix+a` / `prefix+u` / `prefix+t` is active, restore is skipped with an info log; the temporary scene stays untouched.
   - **macOS**: cancel an in-flight placement round and wait up to 2 seconds for the worker to become quiescent; on timeout, log a warning and skip without resetting or re-applying.
3. **Reset**: clear the current scene's `selected_region`; clear all temporary fullscreen flags for the current binding and discard the current binding's live layout (for configured layouts and snapshot scenes alike; a snapshot scene's live split/swap/empty-slot adjustments are discarded with it); clear the global `prefix+f` cycle session.
4. **Resolve the current layout**: if nothing has ever been triggered, or a configured current layout has no compiled variant matching the current displays, log a warning and return silently.
5. **Re-submit**: a configured binding goes through the normal placement pipeline (it may launch missing apps; placement is asynchronous on the macOS placement worker and synchronous on Windows); a snapshot resets its live layout and re-matches and places against the saved snapshot, rebuilding the live layout (see [Save a snapshot](save-layout-en.md)).

---

## What it clears

The resets below run after the early skips in Trigger flow and before the current-layout check.

- **`prefix+o` temp-open layer**: the entire temp-open layer is cleared on dispatch even if the restore is later skipped or rejected; the windows themselves are not closed or moved.
- **`selected_region`**: the remembered region for the currently displayed scene (`scene_layout()`) is cleared. Other bindings' and other snapshots' region selections are untouched. After a configured layout is restored, with no selection: `prefix+f` (cycle region), `prefix+z` (fullscreen), `prefix+x` (close window), and `prefix+d` (collapse region) use region 0; `prefix+g` (focus region) does nothing and logs at info level; `prefix+c` (split region) uses the default split target — the largest visible leaf on the default display (ties broken by larger region id), otherwise the largest visible leaf on any display, otherwise region 0.
- **Temporary fullscreen flags**: all temporary fullscreen flags recorded for the current binding are cleared (for configured layouts and snapshot scenes alike), returning those regions to their normal layout geometry.
- **Live layout and splits**: the current binding's live layout is discarded (for configured layouts and snapshot scenes alike), including splits created by `prefix+c`; a configured layout returns to the compiled TOML regions, while a snapshot scene then re-matches against the saved snapshot and rebuilds its live layout (clearing the `#sN` binding's old slots first and writing them from the new match). Slot memory for configured layouts is not cleared.
- **Cycle session**: the global `prefix+f` region-cycle cursor is cleared for both configured and snapshot scenes, so the next use picks a fresh starting point. (The early skips above return before this reset.)

---

## What it does **not** clear

- The config file itself doesn't change (restore doesn't write TOML).
- Other bindings' `selected_region` / fullscreen / live layout / split state are untouched; a snapshot restore also leaves configured bindings' fullscreen flags and live layouts untouched.
- Already-running app processes are untouched (no restart). A configured restore may launch missing apps through the normal placement path; a snapshot restore never launches or closes windows.
- The mouse is not moved; applying a layout may change window focus. Configured placement follows the normal focus rules; snapshot restore focuses only when at least one window was placed, and on macOS the settled check can skip activation and raise entirely. On Windows, bringing the saved front window to the foreground is best-effort and may be refused by the OS.
- **Temporary layouts**: a temporary scene created by `prefix+a` app tiling, `prefix+u` display tiling, or `prefix+t` tile-recent is unaffected — `prefix+r` skips it and does not touch its windows, and the resets above do not run. Unlike re-triggering a binding, `prefix+r` does not leave the temporary scene (leaving a temporary scene only suspends it and keeps its state; you can return to it later with `prefix+l`).
- Slot memory and MRU order for configured layouts are not cleared, and repeated restores do not rotate candidate windows. Recording the same current layout is deduplicated, so layout history (including the `prefix+l` bounce target) and `prefix+w` recency order are unchanged.
- The snapshot store is not modified or deleted.

---

## Difference from re-triggering the same binding via `prefix+<key>`

Re-triggering `prefix+<key>` targets that configured binding; `prefix+r` targets whichever scene is current (a configured layout or a snapshot). `prefix+r` works for snapshots, which have no direct chord.

| Aspect | Re-triggering `prefix+<key>` | Pressing `prefix+r` |
|---|---|---|
| Target | That configured binding | Current scene (configured layout or snapshot) |
| Temporary scene | Leaves the temporary scene and applies the binding | Skips when a temporary scene is active |
| Remembered region | Kept | Cleared for the current scene |
| Fullscreen / live layout | Kept; existing live layout and splits are reused (live layout is reset only if the matched variant changes) | Cleared and discarded before re-applying (configured layouts and snapshot scenes) |
| Cycle session | Kept | Cleared globally |
| Placement | Normal configured placement (may launch missing apps) | Same for configured layouts; a snapshot re-matches against the saved snapshot and rebuilds its live layout |
| Layout history | Same-id record is deduplicated when the layout is already current | Same-id record is deduplicated when the layout is already current |

The practical difference is that `prefix+r` does not depend on remembering the current binding key, but it also never switches to a different scene: if a configured current layout no longer matches the current displays, it does not pick another layout (use `prefix+w`).

---

## Rejection conditions

On dispatch, the entire `prefix+o` temp-open layer is cleared first, even for a rejected restore. The early-skip rows (active temporary scene, macOS tile job in flight, macOS quiesce timeout) return before the reset step; every other row below runs the resets in "What it clears" first.

| Situation | Behavior |
|---|---|
| Active temporary scene (`prefix+a` / `prefix+u` / `prefix+t`) | Log only; restore skipped; no resets; the temporary scene stays untouched |
| macOS tile job still in flight | Action skipped immediately; debug log only; no toast; no resets |
| macOS placement worker did not become quiescent within 2 seconds | In-flight round canceled and pending layout intent cleared; warning log only; restore skipped; no resets or re-apply |
| No current layout (nothing has been triggered yet) | Warning log, silent; resets already ran |
| Configured current layout has no compiled variant matching the current displays (e.g. after hot-plug or reload) | Warning log, silent; resets already ran; pick a matching layout via `prefix+w` first |
| macOS Accessibility unavailable or lost while applying a configured layout | Warning log plus toast "Accessibility permission was revoked" (secondary "Re-grant it in System Settings"); placement aborted; resets already ran |
| Current snapshot no longer exists in the snapshot store | Warning log plus toast "No restorable windows"; nothing applied; history unchanged |
| macOS snapshot restore cannot return the involved displays to their home desktop | Home-desktop failure toast: "Desktop {n} shortcut required" when the shortcut is missing, otherwise "Cannot return to the target display’s desktop"; restore aborted; displays already switched stay home; history unchanged |
| Snapshot restore placed 0 windows and was not canceled (all windows missing, saved displays gone, or windows unmovable) | Toast "No restorable windows"; no raise or focus; current layout and history unchanged |
| macOS snapshot restore was canceled or superseded by a newer layout/user intent | Stops silently; no toast; no history update; partial window moves are not rolled back |
