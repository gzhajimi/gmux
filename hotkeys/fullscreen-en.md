---
title: prefix+z — Region temporary fullscreen
---

# prefix+z — Temporarily fullscreen the selected region

> **Language** · [中文](fullscreen-zh.md) · **English** · [日本語](fullscreen-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+z` enlarges the selected region's current window to fill the **entire display's work area** (avoiding the taskbar / Dock); press it again to leave temporary fullscreen. Ordinary regions return to their original rectangle; regions marked `is_native_maximize` return to the maximized state.

> **Snapshot scenes:** when a snapshot scene has a live layout (its in-memory scene), `prefix+z` works like an ordinary layout; fullscreen flags use the same `(binding, variant, region)` keys, here `(#sN, #sN, region)`. Leaving fullscreen restores the same-display scene windows in region-z order (the window returns to its region's z layer; overlapping neighbours may cover it) and focuses the restored frontmost-z window; the flag survives switching away and back; `prefix+r` on a snapshot scene clears the current binding's fullscreen flags; deleting a snapshot clears them. Without a live layout on the snapshot scene (for example right after a reset before it is rebuilt), the action is still a no-op and only logs. See [Save a snapshot](save-layout-en.md).

> Default chord: `z` · Config key: `fullscreen` · Change in Settings → Hotkey → Region operations

---

## Trigger flow

```
1. (optional) press prefix+q N    select a region; if you skip, region 0 is the default
2.            press prefix+z      the target window enlarges to fill the display work area
3.        press prefix+z again    leave temporary fullscreen and restore placement
```

> One-shot: `prefix+q` → `z` → `digit` selects that region and runs this action immediately (see [prefix+q](show-regions-en.md)).
>
> This also works in a temporary tile scene (opened with `prefix+a` / `prefix+u` / `prefix+t`); when leaving the temporary scene, windows marked fullscreen there are restored to their original leaf rectangles (the marks are kept), and they are fullscreened again when you return with `prefix+l`.

On macOS, after the target region and its window have been resolved, and before toggling fullscreen, gmux settles the target region's display back to its home desktop (a display already home is skipped; in shared-Spaces mode the group is switched once). If settling fails, it shows the home-desktop failure toast and aborts without changing the fullscreen state. With no current scene, an invalid target region, or a dead target window, the action is silently skipped before settling, so no desktop switch occurs.

---

## Why it's called "temporary fullscreen"

It **does not modify the variant**:

- The state exists only as runtime fullscreen flags in the engine, keyed by `(binding, variant, region)`; it is not written to TOML and does not modify variant definitions.
- Switching to another binding and back: as long as you return to the same `(binding, variant, region)`, the flag persists and later placements keep treating it as whole-work-area fullscreen; if the variant or region changes, the old flag no longer matches the current scene and has no effect; dead-region cleanup removes the matching flag for a removed region under the current variant.
- `prefix+r` (restore) clears only the **current binding's** region fullscreen flags, then re-applies the current layout (an ordinary layout is re-applied from TOML; on a snapshot scene the live layout is reset and re-matched against the saved snapshot); other bindings' flags stay untouched. Restore in a temporary scene is skipped.
- Closing the region's current window (`prefix+x`), collapsing the region (`prefix+d`), dead-region cleanup, deleting a snapshot, config reload, recompile triggered by a license tier change, and display topology re-detection clear the matching or all fullscreen flags; replacing a region's window (replace) preserves that region's fullscreen flag; submitting/switching a snapshot does not clear existing flags.
- In a temporary tile scene, `prefix+z` uses the temporary scene's own `(binding, "temp", region)` flag; leaving the temporary scene only suspends it (flags, selection, slots, and the rest of its state are kept) and physically puts the flagged windows back to their original leaf rectangles (600 ms verification; failure is only logged); returning to the temporary scene with `prefix+l` fullscreens them again. The flags, selection, and slots are discarded only when the temporary scene is cleaned up (evicted from the history slots, or on a reset).
- In a snapshot scene regions may overlap and z is a property of the region (0 is frontmost; the initial z is the snapshot entry index): entering fullscreen temporarily puts the target on top as a cover (without changing z); leaving fullscreen restores the same-display scene windows in region-z order, so the target returns to its region's z layer (overlapping neighbours may cover it) and focus goes to the restored frontmost-z window rather than the target. Configured layouts and temporary scenes restore the same way on exit (configured layouts use the region-index z; a temporary scene's z is recorded from its placement order when the tile installs). Split children inherit their parent region's z, and swapping regions exchanges only occupants, leaving z on the original region.

---

## Same-display single-fullscreen rule

Within the same binding and variant, when `prefix+z` promotes a new fullscreen region, the engine first demotes other fullscreen regions on the same display:

> If region 1 on display A is already fullscreen and you fullscreen region 2 on display A in one chord — `prefix+q` → `2` → `z`:
> - The engine first clears region 1's fullscreen flag and restores it to its region rectangle (`is_native_maximize` regions use `place_maximized`; others use `place_window_verified` with a 600 ms verification budget to return to the original rectangle).
> - Then promotes region 2 to fullscreen with `place_maximized`.

Demotion only applies to other regions in the current live layout that are still visible, on the same display, in the same binding and variant, and marked fullscreen. If the target region is not among visible leaves (for example, resolution fell back to the compiled region), demotion is skipped, but the target is still marked fullscreen and maximized. If another region's window is missing or dead, only its flag is cleared and no geometry restore is attempted; if a demote or restore placement does not settle, only a warning is logged and no prompt is shown.

Cross-display regions do not interfere with each other: region 1 fullscreen on display A and region 3 fullscreen on display B can coexist. Flags of other bindings or other variants are also unaffected.

---

## Interaction with cycle_region (`prefix+f`)

If the selected region is currently fullscreen (the `(binding, variant, region)` flag is set):

- The next window cycled in by `prefix+f` **inherits the fullscreen flag** and is placed at whole-display work-area size; after a successful placement it is written into the region's slot and the flag remains:
  - Windows: uses `restore_if_needed` + `move_window` to place it at `display.work_area` (a normal-state window filling the work area; it does not call `SW_MAXIMIZE`).
  - macOS: uses the maximize plan, ending in `place_maximized` to move it to the display's visible work area without entering native fullscreen.
- This lets you "fullscreen-rotate" through multiple windows of the same app.
- If the region has no fullscreen flag, the native-maximize rules for cycling are as described on the [cycle_region](cycle-region-en.md) page.

---

## Interaction with close_window (`prefix+x`)

After `prefix+x` closes the region's current window, or `prefix+d` collapses that region, the region's fullscreen flag is also cleared. The next window placed there won't be affected by the stale flag.

---

## Rejection conditions

All of the following are rejected before settling the home desktop, so no desktop switch occurs:

| Situation | Behavior |
|---|---|
| Current snapshot scene has no live layout (for example right after a reset before it is rebuilt) | Silent (log only) |
| A macOS tile job is running | Silent skip (all region actions are gated) |
| No layout currently available / cannot determine the current scene's variant | Silent |
| Target region (the selected region, otherwise region 0) has no matching region in the current scene | Silent; also clears the stale fullscreen flag for that `(binding, variant, target)` |
| The target region's slot has no window | Silent; also clears that stale fullscreen flag |
| The target window is dead | Silent; also clears that stale fullscreen flag |
| On macOS, the target region's display cannot be settled to its home desktop (missing or disabled "Switch to Desktop N" shortcut, unavailable desktop, or topology mismatch) | Shows the home-desktop failure toast ("Desktop {n} shortcut required" when the shortcut is missing or disabled, otherwise "Cannot return to the target display’s desktop"); aborts this fullscreen action |

---

## Not a real fullscreen API

"Fullscreen" here means filling the display's visible work area (avoiding the taskbar / Dock) on both platforms — it is **not** the operating system's exclusive fullscreen or native fullscreen (it never creates or enters a native-fullscreen Space); on macOS, however, it first settles the target display back to its home desktop:

- Windows: entering uses `place_maximized` (if the window is on another display, it is first restored and moved to the target display's work area with `SetWindowPos`, then activated and `maximize_native` → `ShowWindow(SW_MAXIMIZE)`). This is ordinary maximized-window state, not the exclusive fullscreen of Win+Shift+Enter; it does not trigger a display-mode switch and does not push games into the fullscreen rendering path.
- macOS: entering uses `place_maximized`, which uses AX to set the window geometry to the target display's visible work area (`visibleFrame`); it does not toggle AppKit native fullscreen and never creates or enters a native-fullscreen Space. Before acting (enter or exit), it first settles the target region's display back to its home desktop (a failure is toasted and aborts the action).
- Exiting: an ordinary region is returned to its original region rectangle with `place_window_verified` (600 ms verification budget; on macOS a verification failure is only logged); an `is_native_maximize` region uses `place_maximized` (still `SW_MAXIMIZE` on Windows and the visible work area on macOS). After restoring geometry, the same-display scene windows are raised back in region-z order and focus goes to the restored frontmost-z window (configured layouts: region-index z; temporary scenes: placement-order z recorded at install).
