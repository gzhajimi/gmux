---
title: prefix+s — Save the current layout
---

# prefix+s — Save the current window layout as a snapshot

> **Languages** · [中文](save-layout-zh.md) · **English** · [日本語](save-layout-ja.md)

[← Back to settings help](../settings-help-en.md)

`prefix+s` reads the current window arrangement and saves it as a **layout snapshot**, appended to the layout navigation sequence (`prefix+n / p / l` and `prefix+w`) after configured layouts as a synthetic scene. Snapshots live only in process memory: quitting gmux discards them, nothing is written to the config file, and snapshot IDs are never persisted to `layout_usage.json`.

On dispatch, `prefix+s` first clears the entire `prefix+o` temp-open layer (the windows themselves are not moved or closed), before any precondition check. A successful capture records the new snapshot as the current layout and moves it to the front of the in-memory usage LRU, and shows the toast "Saved layout snapshot (N windows)"; `prefix+n/p/l`, `prefix+w`, and `prefix+r` continue from it (when a temporary scene is active it is not recorded as current and the history slots do not change; see below).

If a temporary scene (`prefix+a` / `prefix+u` / `prefix+t`) is active, the snapshot is still captured, stored, appended to the navigation sequence, moved to the front of the in-memory usage LRU, and toasted, but it is **not recorded as the current layout and the `prefix+l` history slots do not change**: the temporary scene stays on screen as the current scene, the scene before it remains the `prefix+l` return target, and `prefix+r` remains skipped. So `prefix+l` inside the temporary scene still returns to the scene before it; after you leave the temporary scene for another scene, the temporary scene becomes the previous scene and can be returned to with `prefix+l`; the new snapshot is reached through `prefix+w` or `prefix+n / p`. Saving itself does not clear the active temporary scene, `selected_region`, fullscreen flags, live layout, cycle session, or slot memory.

Saving works from any scene (configured layout, temporary scene, or snapshot scene); which windows are captured is governed by the platform filters below.

An empty capture leaves the snapshot store, current layout, history, and LRU unchanged and shows "No windows to save", but still consumes one snapshot sequence number, so later labels can have gaps. Pre-capture failures on macOS (see Limits) abort before consuming a sequence number.

> Default chord: `s` · Config key: `save_layout` · Change in Settings → Hotkeys → Layout navigation

---

## Which windows are captured

The capture reads windows currently present; the following platform filters decide which are eligible.

- **Windows**:
  - Top-level windows that are visible, unowned, not `WS_EX_TOOLWINDOW`, not DWM-cloaked (for example on another virtual desktop or a suspended UWP surface), and not the UWP inner `Windows.UI.Core.CoreWindow`. Empty titles are deliberately allowed.
  - Minimized windows are skipped.
  - Windows of gmux's own process (including the OSD) are excluded.
  - Geometry uses the visual rectangle: DWM extended frame bounds, falling back to `GetWindowRect` when unavailable.
  - App identity follows normal app grouping: UWP frame windows use `uwp:<AUMID>`, other windows use the lowercased executable name; the display name comes from the same identity source (UWP falls back to the window title, then the package part of the AUMID).
- **macOS**:
  - Only running, non-terminated, non-hidden apps are queried; apps hidden with `Cmd+H` and gmux itself are excluded.
  - Only ordinary AX windows qualify: role `AXWindow`, subrole empty, `AXStandardWindow`, or `AXDialog`, with a readable frame at least 100×100. The window must also correspond to a real CG window (`layer >= 0`, bounds at least 100×100).
  - Only windows on each display's home Space are captured. Minimized windows, native fullscreen windows, windows on other Spaces, and windows without a real CG surface are skipped.
  - Home-Space windows not currently on screen (for example while their display shows another Space) are still captured: on-screen real windows come first in front-to-back order, then remaining home-Space windows by the global CG all-list order.
  - Windows of gmux's own process (including the OSD) are excluded.
- **Common rules**:
  - Windows exposed below the visibility threshold (next section) are then skipped.
  - For display attribution, the platform's `display_hint` is accepted only when exactly one current display has the same `display_key` (EDID + orientation); otherwise the window is attributed to the display containing its rectangle center. A window whose center is on no current display (for example from an unplugged screen) is skipped.
  - The final z-order is compacted to `0..n` after skips, preserving front-to-back order.

---

## Visibility threshold

- For each window, `exposed area = the sum of intersections with each unique display area − the area covered by windows above it in z-order`; the ratio is `exposed area ÷ the window's full area` (including off-screen parts), clamped to 0–100 (empty or zero area counts as 0). A window exactly at the threshold is kept; only below is skipped.
- `[engine].snapshot_min_visible_percent` defaults to 50 and accepts 0–100; values above 100 are rejected by config validation. Setting it to `0` disables the filter.
- Edit it in Settings → System → Engine → Snapshot window visibility threshold, or write the key into `config.toml`.
- Skipped windows still count as occluders for the windows below them; mirrored displays with identical bounds count their screen area only once.

---

## What a snapshot stores

- Each window's app identity (`app_key`), display name, optional icon source, title, window class (Win32 class name on Windows; AX role / subrole / CG layer on macOS), captured window ID, display identity (`display_key`, EDID + orientation), saved display index and display bounds, position and size relative to the display origin (x/y/w/h; hanging off screen is allowed), and z-order.
- Saved z-order is sorted front-to-back and compacted to `0..n`. Each current window can be matched at most once.
- Restoring a snapshot matches saved windows in this priority order:
  1. **Exact captured ID**: a current window with the same ID that is unused, has the same `app_key` and the same window class; the title may have changed.
  2. **Alive probe for IDs absent from the current capture**: for a saved window whose ID is not in the current capture (usually minimized), the platform checks whether that exact window still exists with matching identity and state. Windows: the window exists, is not cloaked, passes the same top-level eligibility and Win32 class checks, is minimized (`SW_SHOWMINIMIZED`), does not belong to gmux, and has the same `app_key` (UWP matched by AUMID); suspended UWP frame windows may still match. macOS: the app is running and eligible, the window is on the home Space, the packed AX ID matches, it is minimized, not native fullscreen, the AX role matches (subrole ignored), and it reports a usable AX frame at least 100×100; the home-Space check fails open when attribution is unavailable. An alive hit does not consume an unused current candidate.
  3. **Descriptor fallback**: an unused current window with the same `app_key` and the exact same title. Same-class candidates are preferred over different-class ones; a different class is accepted only when the saved title is non-empty — an empty saved title requires the same class. Ties take the frontmost candidate (lowest current z).
  4. Unmatched windows are skipped; missing apps are **never** launched.
- **Display lookup**: a saved window finds a current display by `display_key`: if the saved display index is still valid with the same key it is preferred, otherwise the first current display with the same key is used. If no display matches, that window is skipped and never moved.
- **Geometry**: the target is the current display bounds origin + the saved relative origin, with saved width and height unchanged. When the current display's width and height both equal the saved bounds, coordinates are reproduced exactly, including windows deliberately left past a screen edge; if either dimension differs, each axis's origin is clamped into the current display only when the window's size on that axis is no larger than the display; an axis where the window is larger than the display is not clamped. Window sizes are never changed.
- Maximized windows are stored geometrically: they are restored as ordinary windows of the same position and size, and the maximized state is not preserved.
- With nothing to save, gmux shows "No windows to save", creates no snapshot, and leaves the snapshot store, current layout, history, and LRU unchanged; it still consumes a sequence number (so labels may skip).

---

## Switching snapshots

**Navigation and listing**

- Snapshots appear in the `prefix+w` list under the "Snapshot" profile label and are labelled automatically `.s1`, `.s2`, and so on; since snapshots have no `prefix+<key>` chord, no bracketed key is shown. Labels use the monotonically increasing sequence, so gaps are expected after an empty save.
- `prefix+w` opens with the "Recently used" sort by default (most recently used first); `Tab` toggles between "Recently used" and "Original order" (configured layouts first, then snapshots in creation order) for the current picker session only. Using a scene moves it to the front of the in-memory LRU; snapshot IDs are never persisted to `layout_usage.json`.
- `prefix+n/p` step through configured layouts followed by snapshots in creation order, starting from the current scene; `prefix+l` toggles between the two most recently current scenes. Selecting a snapshot, a binding, or a `prefix+l` target leaves a temporary scene first (leaving only suspends it, so the temporary scene can still be returned to with `prefix+l`).
- In `prefix+w`, pressing `x` on a snapshot card (the footer shows `x delete snapshot`) deletes that snapshot. It is ignored on configured cards and while search is active. Deletion removes the snapshot from the store and the list and forgets its layout history entries (including current/previous), LRU entry, compiled binding, remembered region selection, fullscreen flags, slot memory, live layout, and cycle session. The picker stays open; an in-flight restore is not canceled, and deletion wins over its completion (a deleted snapshot is not recorded again).

**Applying a snapshot**

- Selecting a snapshot (`prefix+w`, `prefix+n/p/l`): the first entry (the snapshot has no live layout yet) matches against the saved snapshot and builds the live layout; re-entry (the live layout still exists) reapplies the live layout without re-matching. Pressing `prefix+r` on a snapshot scene resets the live layout and re-matches against the saved snapshot. Applying a snapshot clears the global `prefix+f` cycle session; remembered region selections are stored per scene (a snapshot scene keeps its own under `#sN`), so selections of other scenes are not erased.
- **macOS home desktop**: before moving windows, gmux returns only the current displays matched by saved windows' `display_key` to their home desktop (a missing saved display is excluded; if none match, no desktop switch is attempted). Shared Spaces may settle the whole shared group. Per-display switching toasts appear, and success hides the switching toast; a display already at home is skipped. If switching fails, the restore is aborted with the home-desktop failure toast ("Desktop {n} shortcut required" if the shortcut is missing or disabled, otherwise "Cannot return to the target display’s desktop"); displays already switched stay home and are not rolled back.
- **Planning**: gmux captures the current windows and matches them with the priority rules above (including the alive probe for minimized windows). Unmatched windows and windows whose saved display is gone are skipped; missing apps are **never** launched and existing windows are never closed. Only matched snapshot windows are repositioned; other windows are not moved. On success the match result and the unmatched entries (empty slots) build an in-memory live layout; entering the same snapshot again while that live layout still exists does not re-match and instead reapplies the live layout.
- **Re-entry (live layout still exists)**: reapplies the in-memory live layout — cleans up closed windows, restores minimized windows, places per fullscreen flags, raises by z order, and focuses the topmost window; missing/closed windows stay as empty slots with no automatic refill (no app discovery, no replacement launch, no MRU fill-in). Region actions work after entry (see below).
- **Placement and focus — Windows**: each matched window is restored if minimized and moved exactly to the target rectangle. A window counts as placed only if its readback is within tolerance: origin ±4 px; the size may grow by at most 4 px or shrink by at most 24 px relative to the target. A window matched through the minimized-window alive probe gets one retry after 120 ms if the first readback is not close enough; other windows get one pass. If at least one window is placed, the matched group is raised back to front (saved z order) and gmux tries to bring the saved frontmost matched window (lowest z) to the foreground; the OS may refuse. If zero are placed, nothing is raised or focused.
- **Placement and focus — macOS**: alive-matched minimized windows are restored first, then all matched windows are moved in a batch (up to 500 ms). If at least one is placed, gmux checks whether the screen already matches the snapshot: every onscreen window must have a known display attribution, each matched window must sit on its saved display, and on each display the snapshot windows must occupy the frontmost consecutive positions in saved z order without external windows interleaved; any doubt counts as not settled. If settled, activation and raising are skipped entirely. Otherwise each display's saved frontmost window is focused (the saved global frontmost last), then the whole matched group is raised back to front. If zero are placed, nothing is raised or focused.
- **History and result**: only when at least one window was placed, the restore was not canceled, and the snapshot still exists is the snapshot recorded as the current layout (a same-id record is deduplicated; `prefix+l` and LRU update when the current scene changes). If zero windows were placed and the restore was not canceled, gmux shows "No restorable windows" and leaves current layout and history unchanged. A macOS restore canceled or superseded by a newer layout/user intent stops silently with no history update. Partial window moves are never rolled back. If the snapshot is missing from the store, gmux logs a warning and shows "No restorable windows" without applying anything.
- **Scene actions on a snapshot**: `prefix+r` clears the selection, clears the current binding's fullscreen flags, resets the live layout, and re-matches and places against the saved snapshot (rebuilding the live layout), symmetric with a configured-layout restore. When a snapshot scene has a live layout (its in-memory scene), `q` / `z` / `e` / `c` / `x` / `d` / `g` work through the same implementation as ordinary layouts; adjustments live only in the in-memory scene (kept when switching away and back) and are not written back to the snapshot, and only `prefix+r` resets them; missing/closed windows stay as empty slots with no automatic refill; regions may overlap and z is a property of the region (swapping exchanges occupants but not z, split children inherit their parent's z, and leaving fullscreen restores the same-display windows in region-z order with focus on the restored frontmost-z window); `f` remains a no-op on snapshot scenes; without a live layout, region actions are no-ops (log only). If the `prefix+o` temp-open layer is non-empty, `prefix+x` and `prefix+d` handle its top entry first. `m` works: it swaps the display ownership of the snapshot's windows belonging to the two displays in the snapshot store (display matching follows the same `display_key` rule, preferring the saved index), applies it to the live layout (live split/swap/empty-slot adjustments are kept), then re-submits; `prefix+r` returns to the swapped snapshot; relative geometry, saved display bounds, z-order, and window identity are unchanged, and if no window changes it only logs, while reapply errors also log only. `o` works and treats the snapshot's windows as claimed (saved captured IDs, current matches, and the windows bound to live-layout leaves — including windows brought in by adjustments), so it picks an unused window or launches a new instance instead of reusing a window the snapshot arranged. `s` captures the current windows (including adjustments) as a new snapshot; `a` / `t` can be used and replace the scene with a temporary scene once tiling runs; navigation and `prefix+w` work normally.

---

## Limits

- Snapshots are not persisted; restarting gmux clears them. Config reloads, license-tier changes, recompilation, and display hot-plugs keep stored snapshots and reattach their synthetic bindings (skipping existing IDs); they never write TOML or `layout_usage.json`.
- There is no fixed limit on the number of snapshots or windows per snapshot; snapshots are held in process memory only.
- The Free tier neither locks snapshots nor counts them against the configured binding limit; synthetic snapshot bindings are never free-tier locked.
- Saving limits and preconditions:
  - **macOS Accessibility**: if Accessibility permission is unavailable or lost, saving logs a warning and shows "Accessibility permission was revoked" (secondary "Re-grant it in System Settings"), and aborts before capture or consuming a sequence number.
  - **macOS placement worker**: before capture, gmux cancels an in-flight placement round (incrementing epoch/generation and clearing pending layout intent) and waits up to 2 seconds for the worker to quiesce; on timeout it logs a warning only and skips the save without a toast or consuming a sequence number.
  - **macOS home desktop**: gmux always settles all displays to their home desktop before capture; per-display switching toasts appear, already-home displays are skipped, and success hides the switching toast. Failure (a missing or disabled "Switch to Desktop N" shortcut, an unavailable desktop, or a display topology mismatch) shows the home-desktop failure toast ("Desktop {n} shortcut required" when the shortcut is missing or disabled, otherwise "Cannot return to the target display’s desktop") and aborts the save; displays already switched stay home.
  - **Empty capture**: as above, shows "No windows to save", creates no snapshot, leaves current layout/history/LRU unchanged, and consumes one sequence number.
  - **Saving while a temporary scene is active**: the snapshot is captured, stored, appended to the navigation sequence, moved to the front of the LRU, and toasted, but it is not recorded as the current layout and the history slots do not change; the temporary scene stays on screen and `prefix+r` remains skipped until you leave it. After leaving, `prefix+l` returns to the temporary scene, and the snapshot is reached through `prefix+w` / `prefix+n / p`.
- Restore limits:
  - A snapshot whose matched display is missing skips those windows; if no window can be placed, the result is handled as "No restorable windows" above.
  - On macOS, if returning the involved displays to the home desktop fails, the restore aborts with the home-desktop failure toast and displays already switched stay home.
  - Zero placed windows or canceled restores do not update current layout/history; partial window moves are not rolled back.

---

## See also

- [`prefix+w`](list-layouts-en.md): list and switch layouts, including snapshots.
- [`prefix+n / p / l`](next-layout-en.md): navigate across bindings and snapshots.