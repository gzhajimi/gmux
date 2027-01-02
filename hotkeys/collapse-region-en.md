---
title: prefix+d — Collapse region (minimize window)
---

# prefix+d — Collapse the selected region, minimizing its window

> **Language** · [中文](collapse-region-zh.md) · **English** · [日本語](collapse-region-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+d` **minimizes** the current window in the selected region and immediately reclaims its tile in the layout. Unlike [`prefix+x`](close-window-en.md), it **doesn't close** the window — the app keeps running and the window is fully recoverable. If the `prefix+o` temp-open layer is non-empty, it handles the top entry first: when the entry is still valid, it minimizes that window and does not touch the selected region (see [prefix+o — Open window](open-window-en.md)).

> **Snapshot scenes:** when a snapshot scene has a live layout (its in-memory scene), `prefix+d` works like an ordinary layout; but a snapshot scene only matches the saved snapshot and never discovers or launches apps, so reclaiming a top-level region's window keeps the region as an empty slot with no automatic refill (`prefix+r` re-matches against the saved snapshot). The temp-open layer is still handled before the snapshot check, so a window opened by `prefix+o` can still be put away or closed with `prefix+d` / `prefix+x` (see [prefix+o — Open window](open-window-en.md)). Without a live layout on the snapshot scene (for example right after a reset before it is rebuilt), the action is a no-op and only logs. A temporary layout produced by `prefix+a` / `prefix+t` tiling is a real live layout, so region actions work normally there. See [Save a snapshot](save-layout-en.md).

> Default chord: `d` · Config key: `collapse_region` · Change in Settings → Hotkeys → Region operations

---

## Why this key exists

`prefix+d` is purpose-built for the "split in a temporary window, reclaim it when done" workflow:

1. Your layout is already arranged and you want to pull up an app for a quick look — use [`prefix+c`](split-region-en.md) to split a region and drop it into the carved-out child, without disturbing the apps you already placed.
2. When you're done, you want to reclaim that temporary tile and hand the space back to its sibling — **but without touching the app** (it may be a browser or terminal you'll keep using).
3. `prefix+x` is the wrong tool here — `x` is [`close_window`](close-window-en.md), which actually **closes** the window, possibly triggering a "Save?" prompt or losing data.
4. `prefix+d` instead only **minimizes** the window (the app stays alive) while merging the child region back into its sibling, restoring the layout to its pre-split shape; you can restore the window later from the taskbar / Dock — stash it when done, zero collateral damage.

> In one line: `prefix+c` opens a temporary window, `prefix+d` stashes it away; reach for `prefix+x` only when you truly want to close.

---

## Trigger flow

```
1. (optional) press prefix+q N    select a region; if you skip, region 0 is the default
2.            press prefix+d      handle the temp-open top entry if any; otherwise minimize the region's current window
```

> One-shot: either `prefix+q` → `d` → `digit` or `prefix+q` → `digit` → `d` selects that region and runs this action immediately (see [prefix+q](show-regions-en.md)).

On macOS, on the region path (temp-open layer empty), after the target region and a valid window are resolved, and before minimizing the window, gmux settles the target region's display back to its home desktop (a display already home is skipped; in shared-Spaces mode the group is switched once). If settling fails, it shows the home-desktop failure toast and aborts without minimizing the window or reclaiming the region. With no available layout, an invalid target region, or a missing window, it silently skips before settling, so no desktop switch occurs. The temp-open layer branch (consuming a window opened by `prefix+o`) is not a region action and does not switch desktops.

---

## Minimize semantics

`prefix+d` handles the temp-open layer first; only when there is no entry does it minimize the selected region's current window.

**Temp-open layer first (LIFO)**

- Whenever the temp-open layer is non-empty, `prefix+d` handles only the top entry and consumes the keypress; it never falls through to the region path.
- The top window still exists, is not minimized, and its current frame is within 8 px of the recorded position on each axis: minimize it via the platform and pop the entry. No region is reclaimed, and layout slot or fullscreen state is not changed.
- The top window is minimized, its frame cannot be read, or the frame differs from the record: show "Temporary window changed", and remove the entry from the temp layer.
- The top window no longer exists: pop the entry silently, with no toast.
- macOS Accessibility is unavailable or lost mid-handling: show "Accessibility permission was revoked" and keep the entry.
- A stale or gone entry never falls back to minimizing the region's window. The temp-open layer runs before the snapshot check and the macOS tile-job check, so it is still handled on snapshot scenes or while a tile job is in flight.
- Apart from `prefix+o` / `prefix+d` / `prefix+x`, any other shortcut or layout binding clears the whole temp-open layer; another `prefix+o` pushes onto it (see [prefix+o — Open window](open-window-en.md)).
- The temp-open layer branch is not a region action and does not switch desktops (does not return displays to the home desktop).

The selected region's window:

- **Windows**: calls `ShowWindow(SW_MINIMIZE)`; the window goes to the taskbar and the app keeps running.
- **macOS**: sets `AXMinimized = true` on the resolved window. Accessibility permission is required; if the window cannot be resolved, it is not minimized. There is no save-confirmation close flow.
- **Not vetoable, no save prompt**: there is no "Save?" handshake and no refusal because of unsaved data.
- **The layout is reclaimed anyway**: whether the platform request succeeds or not, the engine immediately reclaims the target region's tile (see below); if the request fails, the window may stay where it was, but the layout tile has already been removed.
- **Fully recoverable**: restore the window from the taskbar / Dock, or re-trigger the binding (see below).

---

## What happens after collapsing

- The temporary fullscreen flag for the target region is cleared.
- **The target tile is reclaimed immediately**; the layout tree changes the same way as `prefix+x`:
  - If the target is a split child: the child is removed, its sibling is promoted and expands into the parent's position, and the surviving sibling window is moved to the new rectangle, returning the space to the sibling; affected old region ids become invalid.
  - If the target is a top-level (unsplit) region: the node is not deleted; only its window is cleared while its id, position, display, and slot name are kept — the region stays, now as an empty slot.
  - If one cleanup empties an entire split subtree, the root node collapses into an empty region; the top-level region always remains.
- **Related state cleanup**: forget any selection pointing at a reclaimed/invalidated region, clear its fullscreen flag and slot memory across variants for that binding, clear the current scene's binding window assignments, and clear the cycle session.
- The engine does **not** automatically place a new window into the vacated region. A snapshot scene only matches the saved snapshot and never discovers or launches apps, so a top-level region stays an empty slot with no refill; only `prefix+r` resets the live layout and re-matches against the saved snapshot.
- To bring the window back:
  - The window was never destroyed: click it in the taskbar / Dock to restore it.
  - Re-triggering the same binding reuses the current live layout: for configured layouts, a surviving top-level empty slot can be restored and placed again by the binding's normal window discovery (which includes minimized windows); snapshot scene re-entry never discovers or launches apps, and only `prefix+r` re-matches the saved snapshot; a split child that was removed is not recreated by re-triggering the same binding.
  - `prefix+r` resets the current live layout and re-applies the current binding (it is skipped in a temporary tiled scene); temporary split windows that are not part of the binding are not recreated by it.
  - After selecting a region, `prefix+f` cycles other windows of that app.

**Periodic cleanup (including manual minimization)**: the engine also periodically checks leaf windows in the current layout (a timer on Windows, a background probe thread on macOS; interval set by `[hotkey].region_cleanup_interval_ms`, default 1000 ms). Each windowed leaf is classified:

- **Dead**: always reclaimed.
- **Minimized**: reclaimed only when its root subtree (the split tree sharing the same top-level region) still has a **Normal** leaf, so a normal window can absorb the space; when a whole root subtree is minimized (for example Win+D minimizing everything), it is left untouched.
- **Normal / Hidden**: never reclaimed; Hidden (missing or stale macOS probe results count as Hidden) never absorbs space either.

The probe is skipped on macOS when Accessibility is unavailable or lost during the scan, when the layout has changed, or when the layout worker is busy. A standalone top-level region has no same-root Normal leaf to absorb space, so minimizing it manually is not reclaimed by the periodic sweep; when a split child window is minimized manually while its sibling is still displayed normally, that child is also reclaimed and merged by the periodic sweep.

---

## Difference from prefix+x (close)

Both `prefix+d` and [`prefix+x`](close-window-en.md) do the same thing on the layout side: clear the target fullscreen flag immediately and reclaim the target tile — a split child is removed and its sibling expands, while a top-level region stays as an empty slot. The difference is what happens to the **window**:

| | `prefix+d` collapse_region | `prefix+x` close_window |
|---|---|---|
| Windows action | `ShowWindow(SW_MINIMIZE)` | `PostMessageW(WM_CLOSE)` |
| macOS action | set `AXMinimized = true` | press `AXCloseButton`, fall back to `AXCloseAction` |
| Window fate | minimized, stays alive | closed (the app decides) |
| "Save?" prompt / app can veto | no | yes (may show a save panel) |
| Data-loss risk | none | possible (unsaved docs) |
| Reversible | window recoverable; layout tile not restored automatically | no undo; layout tile not restored automatically |
| Target tile reclaimed | yes (immediately) | yes (immediately) |
| Split child reclaimed (sibling expands) | yes | yes |

> Rule of thumb: use `prefix+d` to *stash* a window you'll want back; use `prefix+x` to actually *close* it.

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
| macOS layout-worker quiesce times out | This collapse is skipped |
| On macOS, the target region's display cannot be settled to its home desktop (missing or disabled "Switch to Desktop N" shortcut, unavailable desktop, or topology mismatch) | Shows the home-desktop failure toast ("Desktop {n} shortcut required" when the shortcut is missing or disabled, otherwise "Cannot return to the target display’s desktop"); aborts the collapse without minimizing the window or reclaiming the region |

---

## I collapsed the wrong region

Nothing was destroyed — minimizing is non-destructive.

- The window isn't gone: find it in the taskbar / Dock and click to restore it.
- If it belongs to a top-level empty slot of the current binding, re-triggering the binding (or `prefix+r`) can restore and re-place it through the normal layout flow; a removed split child is not automatically recreated by re-triggering the binding.
- Unlike [`prefix+x`](close-window-en.md), there is no app close flow and no "Save?" dialog to worry about.
