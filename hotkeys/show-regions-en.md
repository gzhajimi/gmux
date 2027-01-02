---
title: prefix+q — Select a region
---

# prefix+q — Show region numbers and select one

> **Language** · [中文](show-regions-zh.md) · **English** · [日本語](show-regions-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+q` opens region selection: it paints each region's number onto the screen and enters region-selection input mode. You can either **just select a region** (type the number, then `Enter`/pause), or **select-and-act in one chord** — in either order: **number first** (`q→digit→action key`, recommended) or **action first** (`q→action key→digit`, the old order, retained). It is not a required prerequisite for every region action: `f / z / g / c / x / d` each have their own no-selection default behavior (see "What if I never selected a region"), and you can also left-click a window in the layout to switch the selection (see the next section).

> **Snapshot scenes:** when a snapshot scene has a live layout (its in-memory scene), `prefix+q` works just like an ordinary layout — the OSD numbers come from the live layout (number = snapshot entry index, aligned with the `prefix+w` cards; overlapping regions' boxes may be drawn on top of each other), and `q:<n>` / `q:<cmd>:<n>` and left-click window selection match an ordinary layout; empty slots can be selected too, `z / g / x / d` are no-ops on them (log only), and `c` can still split. `prefix+f` works on snapshot scenes once a live layout exists. Without a live layout on the snapshot scene (for example right after a reset before it is rebuilt), region actions are still no-ops and only log. Switching to a snapshot does not clear the previous layout's selection memory; a snapshot scene keeps its own selection under `#sN`; deleting a snapshot clears the selection records under the deleted snapshot's binding. See [Save a snapshot](save-layout-en.md).

> Default chord: `q` · Config key: `show_regions` · Change in Settings → Hotkeys → Action chords → Region operations

---

## What is a region

Each region of the current layout = **one slot of one display** (top-left / right half / middle band, etc.). When the OSD appears, it draws a border around every visible region, shows its number in large digits at the center, and shows the app name below the number when nonempty; the currently selected region is marked by a highlighted border.

- **Numbering rules**: an initial layout is numbered 0, 1, 2… consecutively; when no live layout exists yet, the compiled layout's 0-based index is used. A split allocates the two smallest unused ids to its two new children (which may fill holes left by cleanup); after reclaim/merge, visible region numbers may not start at 0 and may be gapped or non-consecutive. The OSD orders visible leaves by ascending id; the displayed number is the actual id, and typed numbers refer to it.
- **Empty regions**: a slot that exists in the layout category but has no app bound is still a region. Its number follows the app-configured regions (ordered by the profile's display order, then the category's slot definition order); the OSD shows only its number, with no app name, and it can be selected like any other region. Once selected, use `prefix+c` to split in or replace an app, or `prefix+e` to exchange a window into it. Actions that need a window (`prefix+f / z / g / x / d`) log and skip on an empty region.
- **OSD feedback**: when `prefix+q` opens, if there is a still-valid selection, that region flashes briefly three times and then holds steady; with no selection it is static. When typing a number before an action key, each valid number previews that region with the same highlight-and-hold (see Pattern 1); a valid commit that was not previewed flashes briefly three times before the OSD hides.

> If no layout is active and there is no temporary layout from `prefix+a` app-list tiling, `prefix+u` display tiling, or `prefix+t` recent-window tiling, `prefix+q` writes a warning log, shows no OSD, and shows no toast — but still enters region-selection input mode; digits cannot select anything, and you can only wait for the timeout or cancel to exit.

The temporary layout formed by `prefix+a` (app-list tiling), `prefix+u` (display tiling), or `prefix+t` (recent-window tiling) is covered too: numbers are assigned consecutively from 0 in visual `(display, y, x)` order; `prefix+q` numbering and selection work, as do the `z` / `g` / `c` / `x` / `d` region actions; cycling windows with `prefix+f` also works in the temporary layout (it skips when no candidates remain, e.g. after `prefix+a` tiled every window of the app). While the temporary scene is retained, its own selection records are kept too: leaving the temporary scene only suspends it, and returning with `prefix+l` restores the selection as it was; the records are cleared only when the temporary scene is cleaned up (evicted from the history slots, or on a reset). On macOS, while a tiling job is still in flight, `prefix+q` can still immediately show the temporary layout and enter selection, but `f / z / g / c / x / d` region actions, `prefix+r` (restore), and display swapping are silently skipped (log only) until the job finishes; Windows has no such background job.

---

## Select a region with the mouse

You can skip `prefix+q`: **left-click a window in the current layout**. As long as it is the window of some visible leaf in the current scene's live layout, its region becomes the "selected region" in the background — no OSD, no highlight refresh, no toast. Then press `prefix+f / z / g / c / x / d` and it applies to that region.

- The click itself behaves normally (activates the window); it is only observed. It does not cancel region-selection input mode (only picker-style phases are canceled by mouse clicks), but if the click switches the foreground app, the foreground-switch auto-cancel still applies.
- Matching searches the current scene's (including temporary layouts) live-layout visible leaves in ascending id order, and **when the same window maps to several leaves, picks the smallest id**. Clicking the desktop, the taskbar, a window outside the current layout, a snapshot scene without a live layout, or when no layout has been triggered **does not** change the existing selection. Recent-window recording depends on resolving and filtering a normal app window: an ordinary app window outside the current layout is still recorded, while system shell windows such as the desktop and taskbar are excluded by the recent-window filter (and on macOS, a click that resolves no window is not recorded either).
- Windows uses the mouse hook to resolve the hit to a root window; if the root window's owner is another top-level window (for example, the Win11 UWP shell), it follows the owner up one hop. macOS resolves the window identity at the click coordinates via AX in the event tap (pid + exact window ID); if no window can be resolved (desktop, Dock, unresponsive AX, private API unavailable, etc.), that click **neither updates the selection nor records a recent window**.
- Coexists with `prefix+q` — both write the same selection memory (see "How long the selection sticks" below).

---

## Four usage patterns

> **macOS Space switching**: opening `prefix+q` for region selection, per-digit previews, and select-only commits (`Enter` or timeout) **do not** switch desktops. Running an action through `prefix+q` in one chord (number first or action key first, i.e. `q:<cmd>:n`) follows the executed action’s rule: `g / c / x / d / z` settle region N’s display home, while `e / f` settle all displays home; a settle failure shows that action’s failure toast and aborts.

### Pattern 1: select a region (number first, select only)

```
press prefix
press q              ← every region on screen shows its number 0 1 2 3 …
press 3              ← type the number (multi-digit OK, e.g. 1 2 = 12)
press Enter          ← lock in the selection (or pause for the input timeout, default 3000 ms)
```

Notes:

- **Difference from the old behavior**: pressing a number digit **does not immediately commit the selection**. On each digit, if the current buffer forms a valid id, the OSD previews that region with a flashing highlight and keeps the numbers visible; press `Enter`, or pause for the input timeout (`input_timeout_ms`, default 3000 ms), to actually lock it in. This is what lets an action key follow the number (see Pattern 2).
- Multi-digit numbers are **typed straight through** — no second `q` needed; each digit resets the input timeout. When the current full number is invalid, neither the selection nor the OSD is refreshed (the previous frame/highlight remains).
- On commit: if the final id is exactly the one just previewed, it does not flash again — the OSD just hides; a valid commit that was not previewed flashes and then hides; an invalid commit closes the OSD without changing the selection (see "What if I pick an invalid number").
- Once locked in, the selection is recorded as the current binding's selected_region and is used directly by the following actions (whether the selection stays or changes after execution is described in Pattern 2):
  - `prefix+f` to cycle through the app's multiple windows in that region
  - `prefix+z` to temporarily fullscreen that region
  - `prefix+g` to jump focus to that region's window
  - `prefix+c` to add a new app into that region (split)
  - `prefix+x` to close that region's current window
  - `prefix+d` to reclaim that region (minimize its window, not close)
- An empty buffer on `Enter`/timeout = cancel (nothing selected; the prior selection is unchanged).

### Pattern 2: select-and-act, number first (recommended)

If you don't want the two-step "select first, act later" flow, **type the number first, then press the action key** — it selects that region and runs the action in one chord:

```
press prefix
press q              ← every region on screen shows its number
press 3              ← type the number (multi-digit OK)
press z              ← action key; runs the action on region 3 immediately (here z = fullscreen)
```

- The action key also **terminates the number input** — pressing it commits the selection and runs the action immediately; no `Enter` needed. If that region was just previewed, the OSD hides and the action runs without flashing again; otherwise it takes the normal valid-commit flash path (closing on the commit flash schedule) and runs the action simultaneously.
- The valid action keys are the chords of the six region actions plus `swap_regions` (using their **current bound keys**, so rebinding carries over; actions cleared/disabled in Settings don't count):
  `g` focus · `f` cycle windows · `z` fullscreen · `d` reclaim · `c` split · `x` close · `e` exchange two regions.
- Selection after execution: `f` / `z` / `g` **do not rewrite** selected_region (an existing selection stays, and with no selection it stays empty — it is not auto-written to region 0); on split success `c` moves the selection to the right/bottom child where the new window lives (the second of the two newly allocated ids), and in replace mode it selects the replaced target; `x` / `d` reclaim the target region and clear the selection of the target and of any region removed/renumbered during cleanup (selections of other unaffected regions are kept); `e` updates the selection first — the target N becomes the current selection and the region selected before the command becomes the previous selection (stays empty if there was none) — then swaps N with that previous region. With three or more regions an empty previous selection means no swap (only the selection updates); with two regions the direct two-region swap still applies. If N is already the current selection, `e` is a silent no-op (no swap, selection unchanged, OSD just closes); an invalid target N (out of range, underlay, missing) is ignored.
- If region 12 exists, the multi-digit `q → 1 → 2 → z` previews digit by digit (1, then 12) and then fullscreens region 12; if 12 is invalid, the action does not run.
- If the target id is invalid, the action key does not run: the OSD closes, the prior selection is unchanged, no action executes, and no toast is shown (see below).

### Pattern 3: select-and-act, action first (old order, retained)

You can still use the old order: **press the action key first, then the number**.

```
press prefix
press q              ← every region on screen shows its number
press z              ← choose the action to run first (here z = fullscreen)
press 3              ← then the digit; selects region 3 and fullscreens it immediately
```

- With the action key first, **a single digit fires instantly** (no `Enter` or second `q`): pressing the digit commits the selection and runs the action, with no per-digit preview; a valid commit flashes through the normal valid-commit path (closing on the commit flash schedule) and runs the action immediately.
- For numbers ≥ 10: after the action key, press a second `q` to enter the multi-digit accumulator (quiet mode; digits are **not** previewed), type the digits, then commit and execute with `Enter` or by pausing for the timeout — `prefix` → `q` → `z` → `q` → `1` `2` → `Enter`.
- `Esc` cancels. Pressing an action key again after the action key (same or another), or pressing a disabled action key (its hotkey was cleared in Settings), cancels as an invalid key (see Pattern 4).
- `q` takes priority as the multi-digit entry: before entering the multi-digit accumulator (whether number-first or action-first, and regardless of whether a region action is currently bound to `q`), pressing `q` only enters the multi-digit accumulator; only with the number first, already in multi-digit mode with a non-empty buffer, and no action key chosen yet can `q` match as an action key.

### Pattern 4: cancel

Ways to cancel after `prefix+q` (canceling does not modify selected_region):

- Press `Esc`: cancel; OSD closes.
- Press `Backspace`: treated as a normal cancel (**not** deleting typed digits); OSD closes. Windows passes it through to the focused window; the macOS event tap swallows it.
- Press `Enter`: with an empty buffer it cancels (after explicitly entering multi-digit mode with a second `q`, Windows swallows this empty `Enter`; otherwise Windows passes it through); with digits in the buffer it commits (selection only; if an action key came first, that action also runs).
- Other invalid keys (an unbound/unrecognized key, a repeated action key, a disabled action key, another `q` while already in the multi-digit accumulator with an empty buffer, or a `q` in a non-empty multi-digit buffer that cannot match an action key, etc.): cancel; OSD closes. Windows **passes the key through to the focused window**; the macOS event tap swallows every key captured during selection mode (including `Esc`, `Backspace`, commit keys, and cancel keys). On macOS, keys that map to no token (arrows, F keys, etc.) are swallowed but **do not cancel** — selection mode keeps waiting and the original deadline continues. On Windows, pressing a pure modifier key does not enter the selection state machine at all: it passes through without canceling or resetting the timer.
- Wait for a timeout — two cases:
  - **No number typed yet** (right after `prefix+q`, action-first before any digit, or after a second `q` before any digit): the input timeout (`input_timeout_ms`, default 3000 ms) cancels.
  - **A number already typed**: the input timeout (`input_timeout_ms`, default 3000 ms) applies, and timing out **submits the typed number as the selection** (selection only; if an action key came first, that action runs too) — it does **not** cancel. Each digit resets the timeout.
- Switching the foreground window/app, display hot-plug, config reload, or licensing tier recompile auto-cancels the current input session (on Windows, real work-area/display geometry changes do too); on Windows gmux's own OSD window does not count as a foreground switch, and on macOS gmux's own app activations are ignored. Manually "Detect displays" does not cancel an in-progress input session, but it does clear selection memory (see below).

---

## How long the selection sticks

- **Persists across chords, isolated per binding**: once selected, until cleared by the events below, `prefix+f / z / g / c / x / d` act on that region of the current scene. Each binding has its own selected_region; switching to another layout/binding and back preserves the original selection; switching to a snapshot does not clear the previous layout's memory. When the current scene is a temporary layout, only the temporary scene's own records are read; a snapshot scene likewise reads only its own `#sN` selection.
- **When it is replaced or moved**: left-clicking a window in the current layout silently replaces the selection with the matched region; on split success, `c` moves the selection to the new child (the second new id), and replace mode selects the replaced target; an invalid number, cancel, empty-buffer timeout, or running `f / z / g` does not rewrite the selection (with no selection those actions also do not auto-write region 0). Running `e` via the region command updates the selection as described in Pattern 2 (target N becomes current, the region selected before the command becomes previous).
- **Cleared by these events**:
  - Config reload (`reload`) or licensing tier recompile: clears all selections.
  - Display redetection: display hot-plug and manual "Detect displays" clear all selections; on Windows, real work-area/display geometry changes use the same clearing path; on macOS, a work-area-only refresh does not clear.
  - `prefix+r` (restore): in a non-temporary scene it clears the current scene binding's selection; in a temporary scene restore is skipped outright and does not clear.
  - The temporary scene being cleaned up (evicted from the two `prefix+l` history slots, or on a reset): clears the temporary scene binding's selection; leaving the temporary scene only suspends it, so its selection is kept and restored when `prefix+l` returns to it; deleting a snapshot: clears the selection under that snapshot binding.
  - Region reclaimed or renumbered: `x` / `d` reclaiming the target, reclamation after a window closes, and periodic cleanup (dead windows, and minimized windows when the same root layout still has a normal window; an entirely minimized display is left untouched) remove leaves; the selection corresponding to the target id and to ids removed/merged/renumbered during cleanup is cleared (matched by binding + id), while selections of other unaffected regions remain.

---

## What if I never selected a region

`prefix+f / z / g / c / x / d` do not all fall back to region 0 when there is no selected_region — each action has its own default target:

- `prefix+f` (cycle windows): uses the selection if set, otherwise region 0; works in temporary layouts and in snapshot scenes with a live layout (skips when no candidates remain); does not modify selection memory.
- `prefix+z` (temporary fullscreen): uses the selection if set, otherwise region 0; does not modify selection memory. If the target is invalid or the window is gone, it logs and skips, and clears that region's stale fullscreen flag.
- `prefix+g` (focus window): **requires a selection**; without one it just logs and skips, with no fallback to region 0; if the selected region has no window or the window is stale, it skips too (log only).
- `prefix+x` (close) / `prefix+d` (reclaim): use the selection if set, otherwise region 0; if the target is invalid or the window is gone, they log and skip (and clear the stale fullscreen flag), without reclaiming the region; for a valid target they reclaim and clear selections of affected regions (see the previous section). If `prefix+o` previously opened temporary windows and that temp-open stack has not been cleared, these two actions handle the stack top first instead of the region selection; `prefix+q` itself clears that stack.
- `prefix+c` (split): uses the selection if set, otherwise `default_split_target` — the largest-area visible leaf on the default display (ties go to the larger id); if the default display has no leaf, it picks by the same rule across all visible leaves; if none, 0. On split success the selection moves to the right/bottom child where the new window lives (the second of the two new ids), and replace mode sets the selection to the replaced target; if the target is not a leaf, it logs and shows a toast (controlled by `silent_op_toast`, default on).
- `prefix+e` (swap regions): exactly two regions swap directly without a selection; with three or more it needs two selections (current and a previous different one) and does nothing when there is no previous selection; targeting the already-selected region via `prefix+q` is a silent no-op.
- `prefix+q` is not a required prerequisite: you can also left-click a window in the layout to make the selection.

Common scenarios:

- Single-region or single-fullscreen layouts: `prefix+f` / `prefix+z` default to region 0; no `prefix+q` needed.
- Multi-region layouts: after selecting a region once with `prefix+q` or by clicking a window, subsequent `f / z / g / c / x / d` directly use that selection without re-selecting each time; `g` requires a prior selection (or click), while `c` picks a default region when none was selected.
- With no current layout: `f / z / g / x / d` all skip silently (no toast, log only when applicable); `c` first applies the first available layout and prompts to press again, or prompts that there is no layout if none is available (both controlled by `silent_op_toast`, default on); `prefix+q` still enters region-selection input mode but shows no numbers (see above).

---

## What if I pick an invalid number

If a typed number is not a valid leaf of the current layout (out of range, in a hole of the live layout, or the id of a post-split container; when there is no live layout, validated by compiled layout index):

- Preview while typing: does not modify selected_region; does not refresh or close the current OSD (it does not flash that region) — the OSD keeps the previous frame (for example, a valid preview from the previous digit).
- On commit (`Enter`, timeout, or an action key): the OSD closes; selected_region keeps its prior value; if an action key came first, that action does not run; no toast.
- Subsequent region actions keep working on the prior selection; if nothing was selected, the actions' no-selection defaults still apply as above.

---

## Timing parameters

| Parameter | Default | Settings location |
|---|---|---|
| Timeout before any number is typed (including action-first before a digit, and after `q` before a digit) | `3000 ms` | Hotkeys → Advanced → Post-command input timeout (`input_timeout_ms`; the old alias `region_input_timeout_ms` is still accepted) |
| Number input timeout (reset on each digit; pausing commits; with action-first it commits and executes) | `3000 ms` | Hotkeys → Advanced → Post-command input timeout (`input_timeout_ms`) |
| Periodic region cleanup interval (probes and reclaims regions for dead/qualifying minimized windows; not OSD refresh) | `1000 ms` | Hotkeys → Advanced → Region cleanup probe interval (`region_cleanup_interval_ms`) |

The effective minimum for `input_timeout_ms` is 500 ms; macOS caps it at 10000 ms, Windows has no cap. The cleanup interval has a 200 ms minimum in the Settings UI. The OSD flash schedule is fixed (0/120/200/320/400/520 ms, three on/off cycles; previews hold at 600 ms, commits hide after 900 ms), independent of the input timeout.