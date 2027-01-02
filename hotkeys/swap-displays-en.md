---
title: prefix+m — Swap displays
---

# prefix+m — Swap display layouts

> **Language** · [中文](swap-displays-zh.md) · **English** · [日本語](swap-displays-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+m` swaps what is on two displays: in a configured layout it swaps the two displays' regions (windows, categories, and apps included), in a temporary scene it swaps the two displays' root-region groups and windows, and in a snapshot scene it swaps which of those two displays the snapshot's saved windows belong to and applies the change to the live scene.

In addition, `prefix+m s …` performs a window-level swap: without touching the layout, it directly swaps all swappable windows on the two displays (see Pattern 6).

> **How it behaves depends on the scene type** (this describes layout-level `m` swaps; the window-level `s` branch does not depend on the scene type — see Pattern 6): all three scene types support swapping, but the behavior differs:
> - **Configured layout**: swaps the current binding's regions on the two displays, recomputes slot geometry for the new displays, and re-applies. Split children are translated by the difference in the two displays' work-area origins (only approximate when the displays differ in size). On macOS, after validation (index, orientation, quiesce, scene stability) and before mutating the layout, only the swapped src/dst displays are settled to their home desktops (provided the layout has at least one region on src or dst; if neither display has a region, it is a structural no-op and nothing is switched). If settling fails, the home-desktop failure toast is shown and the swap aborts with the layout unchanged. The scoped re-apply after a successful swap does not switch any other (source) display.
> - **Temporary scene**: moves the root regions (with their whole subtrees) on the two displays to the opposite display as a group and regrids them in the target display's work area; `mm` always swaps displays 0 and 1 and does not use `quick_swap`. On macOS both swapped displays are first returned to the home desktop (on failure the home-desktop failure toast is shown and the scene stays unchanged; success hides the switching toast); Windows moves the windows directly.
> - **Snapshot scene**: rewrites the ownership of windows belonging to the two displays in the snapshot store and applies it to the live scene (live split/swap/empty-slot adjustments are kept), then re-submits for placement; `prefix+r` returns to the swapped snapshot. The replay settles only those two src/dst displays to their home desktops (not all displays involved in the snapshot), and a settle failure shows the home-desktop failure toast and leaves the snapshot unapplied; if there is nothing to swap it only logs and does not re-submit. See [Save a snapshot](save-layout-en.md).

> Default chord: `m` · Config key: `swap_displays` · Change in Settings → Hotkeys → Displays

---

## Five usage patterns

After `prefix+m` enters swap mode, what you press next performs one of five actions, or cancels:

| Next key | Branch | Use case |
|---|---|---|
| Press `m` again | **Quick swap (mm)** | In a configured layout, swaps the `quick_swap` pair (or current physical displays 0/1 if unset); temporary and snapshot scenes always swap displays 0/1; great for two displays you frequently flip between |
| Digit `N1` then digit `N2` (each 0–9) | **Explicit swap (m+digit+digit)** | Swap two displays by their explicit display numbers; needed when you have three or more displays |
| Digit `N` (0–9) then `Enter` | **Swap with default (m+digit+Enter)** | Swap the chosen display with the default display; only one number to remember |
| Digit `N` (0–9) then `o` | **Open on display (m+digit+o)** | Open the app picker on display `N` (0-based number shown on the OSD) and set it as the sticky target for future `prefix+o` presses; see [prefix+o — Open window](open-window-en.md) |
| `s` then `s` / digit `N` then `Enter` / digit `N` then digit `M` | **Window-level swap (m+s…)** | Swap all swappable windows between two displays (without touching the layout): `s s` swaps the default `quick_swap` pair (physical displays 0/1 if unset), `s N Enter` swaps with the default display, `s N M` swaps the two numbered displays; the first `s` only switches to the window-swap branch and shows the display-number OSD |
| `Esc` / invalid key for the current stage / nothing (timeout) | **Cancel** | Close the OSD without swapping |

The "display-number OSD" normally appears **120 ms** after entering swap mode; if a first digit or the first `s` is pressed within 120 ms it is sent immediately (see Pattern 2 and Pattern 6). When the OSD is shown, the large 0-based number and label (`EDID  WxH`) for each display are built from the current display list. This delay means users hitting `mm` quickly **never see the OSD flicker**. The numbered OSD does not hide on its own; it closes when the swap runs, is cancelled, or times out.

---

## Pattern 1: quick swap (`prefix+m m`)

The most common pattern. **No need to remember numbers**; press m twice to swap. Which two displays are swapped depends on the scene type.

### Which two displays?

**Configured layout:**

- Starting from the currently active binding, the engine picks a variant against the currently connected displays: an exact match for the current display set wins; otherwise a subset match is used; within a pass, the first variant in declaration order wins. Free tier only considers its effective single-display profile.
- It takes `quick_swap` from that variant's display profile; a follower profile inherits its source's `quick_swap` with display names remapped to the follower's own names. The two names resolve against the current physical displays.
- Without `quick_swap`, it swaps the **physical displays at indices 0 and 1 in the current display list** (not the first two displays in the profile order).
- Settings location: Settings → Display Profiles → open a profile editor → expand the collapsed **Advanced** section → set the "prefix+mm display pair" field. The field only appears when the profile preview has at least 2 displays; on a follower profile it is disabled and inherited from the source. Config validation requires exactly two distinct display names that belong to the profile.
- Fewer than 2 connected displays: with 1 display a silent toast "Quick swap needs 2+ displays" is shown; with 0 displays only a log entry is written.
- If no variant matches the current displays, a `quick_swap` label cannot resolve to a physical display, or no layout has ever been triggered, the swap is refused with the corresponding silent toast (see "Rejection conditions" below).

**Temporary / snapshot scenes:**

- `mm` always swaps **displays 0 and 1**, ignoring `quick_swap` and profile order.
- With fewer than 2 displays it is refused with the same hint rules as above; with no root regions to move in a temporary scene or no snapshot windows belonging to those displays, it only logs.

### OSD behavior

- **Finish `mm` within 120 ms**: the OSD has not been sent yet; the whole flow is **completely free of visual disruption**.
- **Press the second m after 120 ms**: the OSD has already appeared; the engine hides it first, then swaps, to avoid a "flash".

---

## Pattern 2: explicit swap (`prefix+m N1 N2`)

Press `prefix+m`, wait 120 ms for the display-number OSD, then press two digits (each a single `0`–`9` key; multi-digit display numbers are not supported).

```
press prefix
press m              ← enters swap mode
wait 120 ms          ← OSD appears, each display shows its number
press 1              ← first display (src)
press 2              ← second display (dst); swap fires immediately
```

### Reading the numbers

On the OSD, each display's center shows its 0-based number and the label `EDID  WxH`. Numbers are generated in the current display enumeration order, and match the numbered OSD shown by "Re-detect" on the Displays page.

### What if the first digit comes very fast

If the first digit arrives within 120 ms (for example `prefix m 1 2` typed quickly), the engine **immediately sends the display-number OSD** instead of waiting out the 120 ms, then waits for the second digit; if the OSD is already showing it stays as is.

### Timeout for the second digit

The swap input timeout is controlled by `input_timeout_ms` (default 3000 ms). Timing starts on entering swap mode; **pressing the first digit resets one full timeout**, giving the second digit a full window. It does not reset on every keypress: once in the second stage only a digit, `Enter`, or `o` continues, and any other key cancels; if either waiting window times out, the sequence cancels and the OSD closes. See "Timing parameters (advanced)" at the end for the effective range.

---

## Pattern 3: swap with the default display (`prefix+m N Enter`)

Press `prefix+m`, wait 120 ms for the display-number OSD, press a single digit `N` (0–9), then press `Enter`. Display `N` is swapped with the **default display** — no second number to type.

```
press prefix
press m              ← enters swap mode
wait 120 ms          ← OSD appears, each display shows its number
press 1              ← the display to move
press Enter          ← swap display 1 with the default display
```

### Which display is the "default display"?

Resolved from the display configuration: in display-profile declaration order, find the first profile that has `first_as_default` in effect (a follower inherits the source's value) **and** **precisely matches** all currently connected displays (same display count, every profile display name maps to a physical display with matching EDID and orientation, and each physical display is matched only once; a subset match does not qualify). The first display in that profile's display list becomes the default display. The free tier only considers its effective single-display profile (the first single-display profile); if no profile qualifies, fall back to physical display 0.

### Bare Enter

Pressing `Enter` before any digit cancels swap mode (same as `Esc`); the key is **not** passed through to the focused window.

### Rejection conditions

Shares the same implementation as explicit swap: `N` out of range, `N` is already the default display (source == destination), no active layout in a configured layout, or orientation mismatch in a configured layout are all refused with only a log entry (no toast). Temporary and snapshot scenes are not subject to the active-layout/orientation checks (see below). Shares the same input timeout (reset once, when the first digit is pressed).

---

## Pattern 5: open app on a specific display (`prefix+m N o`)

After pressing `prefix+m`, wait for the OSD (or type quickly), press a single digit `N` (0–9), then press `o`. The engine first sets display `N` as the target for `prefix+o` and immediately opens the [app picker](open-window-en.md) on display `N`; once you pick an app in the panel, the window is placed on display `N`.

**Sticky override**: from then on, both the picker and window for every `prefix+o` open on exactly that display instead of using the neighbour rule. The target is cleared or updated on process restart, display re-enumeration (hot-plug, work-area change, or manual "Re-detect"), or the next valid `prefix+m+digit+o` overwriting it with a new target. Plain `prefix+o`, config reload, and an out-of-range `mNo` do not clear an existing target.

**Out-of-range digit**: if `N` exceeds the connected display count, the OSD closes and a silent toast "No such display" (secondary "Press prefix+m to see display numbers") is shown; the sequence is cancelled without opening the picker, setting a new target, or clearing an existing sticky target.

This branch does not involve any Space switch and does not return displays to the home desktop.

---

## Pattern 6: window-level swap (`prefix+m s …`)

The existing `prefix+m` subcommands (`m m`, `m N M`, `m N Enter`, `m N o`) perform a **layout-level swap**: in a configured layout they swap the two displays' layout regions, in a temporary scene they swap the root-region groups, and in a snapshot scene they rewrite the saved windows' display ownership in the snapshot store (and apply it to the live scene). The `s` prefix branch performs a **window-level swap**: it directly swaps all swappable windows on the two displays, bypassing the layout entirely. It does not depend on whether there is an active layout; the same rules apply in configured layouts, temporary scenes, and snapshot scenes.

After `prefix+m`, press `s` first to enter the window-swap branch — the first `s` only switches branches and does not execute a swap; if the 120 ms delayed display-number OSD has not been sent yet, it is sent immediately, with the same content as before (numbers and labels only). Then press:

| Next key | Branch | Use case |
|---|---|---|
| Press `s` again | **Quick window swap (`s s`)** | Swap the swappable windows between the default `quick_swap` pair (current physical displays 0/1 if unset) |
| Digit `N` (0–9) then `Enter` | **Swap windows with default (`s N Enter`)** | Swap the swappable windows between display `N` and the default display; default-display resolution is the same as Pattern 3 |
| Digit `N` (0–9) then digit `M` (0–9) | **Swap windows on explicit displays (`s N M`)** | Swap the swappable windows between displays `N` and `M` |

For `s s`, the default pair is resolved in two steps. If there is an active layout (scene/binding) and a variant matches the current displays, it uses the same pair as `m m`: the `quick_swap` from that variant's display profile, resolved to physical display indices through that variant's display label mapping (`label_map`); a follower profile inherits its source's `quick_swap` remapped to its own display names. Otherwise (no active layout, or the current scene matches no variant — e.g. temporary or snapshot scenes), it scans the display profiles in declaration order: the paid tier scans all profiles, the free tier only the effective single-display profile; profiles without `quick_swap` or that do not precisely match the current physical displays are skipped; a follower profile again inherits and remaps its source's value; for the first precisely matching profile that configures `quick_swap`, both labels are resolved (if a label cannot resolve to a physical display, the existing "Quick-swap label "…" not found" toast is shown and resolution aborts). If no matching profile configures `quick_swap`, it falls back to current physical displays 0/1. With fewer than 2 connected displays, the existing "Quick swap needs 2+ displays" hint is used (1 display shows a silent toast, 0 displays log only).

The `s` branch follows the existing swap-session key handling and cancellation rules: `Esc`, timeout (`input_timeout_ms`), or any other invalid key cancels and closes the OSD; a bare `Enter` right after the first `s` cancels; there is no `o` in the `s` branch (pressing `o` cancels); after the first digit, only a digit or `Enter` continues. If the numbered OSD was already showing at the first `s`, pressing the second `s` hides the OSD before executing.

### Participating windows

- Capture and filtering follow the same rules as [Save a snapshot](save-layout-en.md) (`prefix+s`): minimized windows are skipped; only windows whose display ownership resolves to one of the two displays are included (other displays are untouched); occluded and off-screen parts are subtracted from the exposed area, and the exposed area as a percentage of the window area must be ≥ the **"Window swap visibility threshold"** to participate.
- The threshold is set under Settings → Hotkeys, in the "Window swap visibility threshold" field under the `swap_displays` row (config key `[hotkey].swap_min_visible_percent`); default `20` (%), range 0–100, and `0` disables the visibility filter. It is independent of the snapshot visibility threshold.
- On Windows, UIPI-unmanageable (elevated) windows are additionally excluded; windows already placed in a current layout region still participate normally.

### Geometry and window state

- Position and size scale by the **source/target display work-area proportions** (x, y, width, and height are normalized and mapped separately), so windows scale proportionally when the two displays differ in resolution.
- Landscape/portrait and resolution differences are not blocked, and there is no rotation correction; a window changing shape when the two axes have different ratios is expected.
- The mapped rectangle is clamped into the target work area: width and height never exceed the work area, and the position never leaves it.
- Maximized windows **stay maximized** (maximized on the opposite display); normal windows move precisely to the mapped rectangle; minimized windows do not participate.

### No layout changes and no snapshot

- Window-level swap does not re-apply the layout and does not change the current layout / binding / compiled result / LiveLayout / current scene / snapshot list, creates no new snapshot (no `#sN`), and leaves slot memory, the `prefix+f` cycle session, `prefix+t` recents, and the `prefix+q` selection untouched. It works with no active layout.
- After the swap, region positions recorded in the old layout no longer match the actual window positions and are left as-is; pressing a binding or restoring later re-tiles the windows naturally.
- The relative front-to-back order among participating windows is preserved, and the previously frontmost participant stays frontmost; if the original foreground window is in the participating set, it stays foreground after the swap; if it is not (on a third display or filtered out by the threshold), the engine does not steal focus. Non-participating windows are neither raised nor pushed back.

### Platform differences and edge cases

- **macOS**: before swapping, the two involved displays are first returned to their home desktops (the same home-desktop switch as `m`); if settling fails, the home-desktop failure toast is shown and the swap aborts with windows untouched; candidate capture and window moves happen after settling. macOS skips the swap when a tile job is in flight. **Windows** moves windows directly with no home-desktop step.
- Same number twice (e.g. `s 1 1`) or an out-of-range display number: nothing is done; log only, no toast.
- Neither display has swappable windows: a silent no-op; only one display has windows: all its windows move to the other display.
- A failed move for one window does not interrupt the others and only logs; overall success shows no toast.
- Window-level swap does not affect the existing `m` subcommands: `m m`, `m N M`, `m N Enter`, and `m N o` keep their layout-level swap and open behavior unchanged.

---

## Pattern 4: cancel

The window-swap branch (`prefix+m s …`) follows the cancellation, timeout, and key pass-through rules below, with a different key set: the quick-swap key is `s` (not `m`) and there is no `o`; after the first `s`, pressing `m`, `o`, or a bare `Enter` cancels, and after a digit only a digit or `Enter` continues (`Esc`, other keys, and timeout cancel as usual).

Ways to cancel after entering swap mode, split by stage:

- **`Esc`**: cancels in either stage and closes the OSD; the key is **never** passed through to the focused window (neither Windows nor macOS).
- **First stage (before the first digit)**:
  - `Enter`: cancels (bare Enter) and is **not** passed through.
  - Any other key that isn't `m`, a digit, `Esc`, or `Enter` (including `o`, letters, Tab, Backspace, etc.): cancels and closes the OSD if shown. **Windows** passes that cancel key through to the focused window; **macOS** swallows it during capture and does not pass it through.
- **Second stage (after the first digit)**:
  - Only a digit, `Enter`, or `o` continues; pressing `m`, `Esc`, or any other key cancels and closes the OSD (here `m` does not trigger quick swap).
  - **Windows** swallows only `Esc` and passes other cancel keys through to the focused window; **macOS** passes no keys through during capture.
- **Timeout**: after `input_timeout_ms` (default 3000 ms) with no subsequent key since entering swap mode (or since the full reset after the first digit): cancels and closes the OSD.
- **External cancel**: foreground window/app switch (Windows excludes gmux's own OSD window; macOS ignores gmux-induced activations), display hot-plug, work-area change, config reload, or recompile after a licensing-tier change: auto-cancels and closes the OSD.
- **Modifiers/unmapped keys**: Windows modifier keys pass straight through; they neither cancel nor reset the timer. On macOS, unmapped keycodes are swallowed during capture but leave the current swap session active (not cancelled) until timeout or the next recognized key.
- **Mouse click**: a click by itself does not cancel swap (only picker stages cancel on click); if the click switches the foreground, the external-cancel rule above still applies.

---

## Rejection conditions

Even with correct syntax, the engine refuses a layout-level `m` swap in these cases (explicit/default swap hides the OSD before checking; see Pattern 6 for the window-level `s` branch's edge cases):

| Situation | Behavior |
|---|---|
| Swap display number out of range (`src`/`dst` beyond the connected display count, e.g. pressing 3 with only 0/1/2 connected; each digit supports only 0–9) | All swap entry points refuse; log only (`mNo` out of range is handled in Pattern 5 and shows a hint) |
| Fewer than 2 connected displays during quick swap | 1 display: silent toast "Quick swap needs 2+ displays"; 0 displays: log only |
| Same number twice (e.g. `m 1 1`) | Refused; log only (`quick_swap` config validation also requires two different names) |
| No active layout in a configured layout (`current_layout` empty) | Explicit/default: log only; quick swap: silent toast "Quick swap needs an active layout" |
| In a configured layout, quick swap cannot find a variant matching the current displays, or a `quick_swap` label cannot resolve to a physical display | Logs and shows a silent toast "No display profile matches current setup" or "Quick-swap label "…" not found" |
| **Orientation mismatch**: after the configured-layout swap, a top-level region category's orientation is incompatible with its target display (`Any` categories are compatible) | Checked only for configured layouts, on top-level compiled regions; split children, temporary scenes, and snapshots are not checked. Explicit/default: log only; quick swap also shows silent toast "Swap blocked: orientation conflict" (with the reason) |
| Configured layout has no region on either display; temporary scene has no movable root region on either display; or snapshot has no windows belonging to those two displays | Configured layout: structural no-op, no desktop switch; temporary scene / snapshot: log only, skipping the move / re-submit respectively, with no toast |
| On macOS, the two swapped displays cannot be settled to their home desktops (missing or disabled "Switch to Desktop N" shortcut, unavailable desktop, or topology mismatch) | Shows the home-desktop failure toast directly ("Desktop {n} shortcut required" when the shortcut is missing or disabled, otherwise "Cannot return to the target display’s desktop"); aborts the swap and leaves the configured layout / temporary scene / snapshot unchanged (the configured layout attempts settling only after validation and only when src or dst has a region; the snapshot is not applied) |
| macOS tile job still in flight | `prefix+m` is skipped (does not enter swap mode); the `mm` entry also checks again and skips |
| Configured-layout swap timed out waiting for the background placement job to stop, or current layout changed while waiting; temporary-scene swap timed out waiting to stop | Abandons the swap; log/debug log only |
| Configured layout has no compiled result for the current binding | Silent skip |

Orientation mismatch is the most common rejection (configured layouts only). Workaround: add a portrait-suited variant for the binding on the Layouts page, or align the two displays' orientations on the Display Profiles page.

**Silent hint toggle**: quick-swap precondition hints and the `mNo` out-of-range hint are controlled by Hotkeys → Silent action hint (`[hotkey].silent_op_toast`, on by default); when off they only log, and when on the same hint appears at most once every 3 seconds. Home-desktop failure toasts for settling displays during configured-layout, temporary-scene, or snapshot swaps are shown directly and are not controlled by this toggle.

After a successful swap, if re-applying windows fails, the changed current layout or snapshot is not rolled back; only an error log is written.

---

## Relationship to other actions

- Layout-level `m` swaps: successful swaps in configured layouts, temporary scenes, and snapshots all clear the `prefix+f` cycle session (select a region again before cycling); a snapshot swap that changes no windows and does not re-submit leaves it untouched.
- Layout-level swap does not affect the region selected via `prefix+q` (remembered per binding, variant, and region, independent of display order).
- Layout-level swap only changes the current scene: a configured-layout swap rewrites the current binding's in-memory compiled result and live layout (other bindings are unaffected and still follow their own variants next time; the change stays until config reload, re-detect, recompile, or the next swap); a temporary-scene swap changes only its live layout; a snapshot swap rewrites that snapshot store's window ownership and applies it to the live scene (live split/swap/empty-slot adjustments are kept).
- Window-level swap (`prefix+m s …`) only moves windows; it does not read or write the current scene, snapshot, or LiveLayout, and does not clear the `prefix+f` cycle session, `prefix+t` recents, or the `prefix+q` selection.

---

## Timing parameters (advanced)

| Parameter | Default | Settings location |
|---|---|---|
| Swap input timeout (starts on entry; resets once after the first digit) | `3000 ms` | Hotkeys → Advanced → Post-command input timeout (`input_timeout_ms`) |
| OSD delay | `120 ms` | Built-in constant; not adjustable |

`input_timeout_ms` is clamped to at least 500 ms; macOS additionally caps it at 10000 ms, while Windows has no upper cap. OSD numbers are generated when the OSD is shown; the numbered OSD has no independent auto-hide timer and closes when the swap session ends.
