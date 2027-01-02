---
title: prefix+x — Close region window
---

# prefix+x — Close the current window in the selected region

> **Language** · [中文](close-window-zh.md) · **English** · [日本語](close-window-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+x` closes the one window currently in the selected region. It **doesn't restart the app**, it only closes that one window. If the `prefix+o` temp-open layer is non-empty, it handles the top entry first: when the entry is still valid, it closes that window directly and does not touch the selected region (see [prefix+o — Open window](open-window-en.md)).

> **Snapshot scenes:** when a snapshot scene has a live layout (its in-memory scene), `prefix+x` works like an ordinary layout; but a snapshot scene only matches the saved snapshot and never discovers or launches apps, so closing a top-level region's window keeps the region as an empty slot with no automatic refill (`prefix+r` re-matches against the saved snapshot). The temp-open layer is still handled before the snapshot check, so a window opened by `prefix+o` can still be put away or closed with `prefix+d` / `prefix+x` (see [prefix+o — Open window](open-window-en.md)). Without a live layout on the snapshot scene (for example right after a reset before it is rebuilt), the action is a no-op and only logs. A temporary layout produced by `prefix+a` / `prefix+t` tiling is a real live layout, so region actions work normally there. See [Save a snapshot](save-layout-en.md).

> Default chord: `x` · Config key: `close_window` · Change in Settings → Hotkeys → Region operations

> Related: just want to hide the window and keep the app running? Use [`prefix+d`](collapse-region-en.md) — it minimizes the window instead of closing it.

---

## Trigger flow

```
1. (optional) press prefix+q N    select a region; if you skip, region 0 is the default
2.            press prefix+x      handle the temp-open top entry if any; otherwise close the region's current window
```

> One-shot: either `prefix+q` → `x` → `digit` or `prefix+q` → `digit` → `x` selects that region and runs this action immediately (see [prefix+q](show-regions-en.md)).

On macOS, on the region path (temp-open layer empty), after the target region and a valid window are resolved, and before closing the window, gmux settles the target region's display back to its home desktop (a display already home is skipped; in shared-Spaces mode the group is switched once). If settling fails, it shows the home-desktop failure toast and aborts without closing the window or reclaiming the region. With no available layout, an invalid target region, or a missing window, it silently skips before settling, so no desktop switch occurs. The temp-open layer branch (consuming a window opened by `prefix+o`) is not a region action and does not switch desktops.

---

## Close semantics

`prefix+x` handles the temp-open layer first; only when there is no entry does it close the selected region's current window.

**Temp-open layer first (LIFO)**

- Whenever the temp-open layer is non-empty, `prefix+x` handles only the top entry and consumes the keypress; it never falls through to the region path.
- The top window still exists, is not minimized, and its current frame is within 8 px of the recorded position on each axis: close it via the platform and pop the entry. No region is reclaimed, and layout slot or fullscreen state is not changed.
- The top window is minimized, its frame cannot be read, or the frame differs from the record: show "Temporary window changed", and remove the entry from the temp layer.
- The top window no longer exists: pop the entry silently, with no toast.
- macOS Accessibility is unavailable or lost mid-handling: show "Accessibility permission was revoked" and keep the entry.
- A stale or gone entry never falls back to closing the region's window. The temp-open layer runs before the snapshot check and the macOS tile-job check, so it is still handled on snapshot scenes or while a tile job is in flight.
- Apart from `prefix+o` / `prefix+d` / `prefix+x`, any other shortcut or layout binding clears the whole temp-open layer; another `prefix+o` pushes onto it (see [prefix+o — Open window](open-window-en.md)).
- The temp-open layer branch is not a region action and does not switch desktops (does not return displays to the home desktop).

The selected region's window goes through the app's own close flow:

- **Windows**: sends `WM_CLOSE` to the target window (`PostMessageW`), the same signal as the title-bar × button.
- **macOS**: presses the window's standard close button (`AXCloseButton`) with `AXPress`, falling back to `AXCloseAction` when unavailable. Accessibility permission is required; if the window cannot be resolved, no close request is sent.
- **Asynchronous and vetoable**: gmux does not wait for the app to actually close; document apps may show a "Save?" dialog and let the user cancel, and a few apps may ignore the close.
- **The layout is reclaimed anyway**: whether the app ends up closing, hiding to the tray, vetoing, or ignoring the request, the engine immediately reclaims the target region's tile (see below).

---

## What happens after closing

- The temporary fullscreen flag for the target region is cleared.
- **The target tile is reclaimed immediately**, without waiting for the app to actually close; if the app vetoes or ignores the close, the tile is still not kept.
- **How the layout tree changes**:
  - If the target is a split child region: the child is removed, its sibling is promoted and expands into the parent region's position, and the surviving sibling window is moved to the new rectangle; affected old region ids become invalid.
  - If the target is a top-level (unsplit) region: the node is not deleted; only its window is cleared while its id, position, display, and slot name are kept — the region stays, now as an empty slot.
  - If one cleanup empties an entire split subtree, the root node collapses into an empty region; the top-level region always remains.
- **Related state cleanup**: forget any selection pointing at a reclaimed/invalidated region, clear its fullscreen flag and slot memory across variants for that binding, clear the current scene's binding window assignments, and clear the cycle session.
- The engine does **not** automatically place a new window into the vacated region. A snapshot scene only matches the saved snapshot and never discovers or launches apps, so a top-level region stays an empty slot with no refill; only `prefix+r` resets the live layout and re-matches against the saved snapshot.
- To reuse the slot or recover the window:
  - Re-triggering the same binding reuses the current live layout: for configured layouts, a surviving top-level empty slot can be filled again by the binding's normal app discovery/launch and placement; snapshot scene re-entry never discovers or launches apps, and only `prefix+r` re-matches the saved snapshot; a split child that was removed is not recreated by re-triggering the same binding.
  - `prefix+r` resets the current live layout and re-applies the current binding (it is skipped in a temporary tiled scene); temporary split windows that are not part of the binding are not recreated by it.
  - After selecting a region, `prefix+f` cycles other windows of that app; to restore the closed window itself, use the app's own "reopen closed" feature.

**Periodic cleanup (not triggered by `prefix+x`)**: the engine also periodically checks leaf windows in the current layout (a timer on Windows, a background probe thread on macOS; interval set by `[hotkey].region_cleanup_interval_ms`, default 1000 ms). Each windowed leaf is classified:

- **Dead**: always reclaimed.
- **Minimized**: reclaimed only when its root subtree (the split tree sharing the same top-level region) still has a **Normal** leaf, so a normal window can absorb the space; when a whole root subtree is minimized (for example Win+D minimizing everything), it is left untouched.
- **Normal / Hidden**: never reclaimed; Hidden (missing or stale macOS probe results count as Hidden) never absorbs space either.

The probe is skipped on macOS when Accessibility is unavailable or lost during the scan, when the layout has changed, or when the layout worker is busy. A standalone top-level region has no same-root Normal leaf to absorb space, so minimizing it manually is not reclaimed by the periodic sweep; when a split child window is minimized manually while its sibling is still displayed normally, that child is also reclaimed and merged by the periodic sweep.

---

## Rejection conditions

These all describe the region path when the temp-open layer is empty; when the temp-open layer is non-empty, only its top entry is handled as above and the region path is never reached. All of these rejections happen before settling the home desktop, so no desktop switch occurs; the temp-open top-entry path also does not switch desktops.

| Situation | Behavior |
|---|---|
| No layout currently available | Silent (log only) |
| The current scene has no available variant | Silent; does not clear the fullscreen flag |
| Current snapshot scene has no live layout (for example right after a reset before it is rebuilt) | Region action is not executed (log only) |
| selected_region has no available region, no window in that slot, or its window no longer exists | Silent; also clears the stale fullscreen flag for that target region |
| A macOS tile job is still in progress | Action skipped (log only) |
| On macOS, the target region's display cannot be settled to its home desktop (missing or disabled "Switch to Desktop N" shortcut, unavailable desktop, or topology mismatch) | Shows the home-desktop failure toast ("Desktop {n} shortcut required" when the shortcut is missing or disabled, otherwise "Cannot return to the target display’s desktop"); aborts the close without closing the window or reclaiming the region |

---

## What if I close the wrong thing

`prefix+x` follows the app's own close flow. There is **no undo**.

- If the app supports "reopen recently closed" (Ctrl+Shift+T in browsers, IDE "reopen closed"), use the app's native feature to restore.
- If it's a document app, clicking Cancel on the "Save?" dialog avoids the accidental close.
