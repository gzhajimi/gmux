---
title: prefix+c — Add an app to a region
---

# prefix+c — Add an app inside a region (split)

> **Language** · [中文](split-region-zh.md) · **English** · [日本語](split-region-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+c` adds an app to the target region: by default it **splits the region in two** (split), keeping the original app in one half and placing the new app in the other; it can also switch to **in-place replace** (replace), swapping the region's current window for the new app without changing the region layout.

> **Snapshot scenes:** when a snapshot scene has a live layout (its in-memory scene), `prefix+c` works like an ordinary layout (an empty slot can be split too); the two split children inherit the parent region's z (snapshot-scene live layout only; ordinary layouts and temporary scenes still order z by id). Without a live layout on the snapshot scene (for example right after a reset before it is rebuilt), the action is a no-op and only logs. See [Save a snapshot](save-layout-en.md).

> Default chord: `c` · Config key: `split_region` · Default mode: `[hotkey].split_default_mode` (`split` / `replace`, default `split`; change in Settings → Hotkeys → Advanced → "App picker default mode") · Rebind in Settings → Hotkeys → Action chords → Region operations

---

## Trigger flow

```
1. press prefix+q N      ← select region N (optional; see fallback below)
2. press prefix+c        ← the app picker popover appears (loads a layout first if none is active)
3. type a keyword / pick a leading [digit], press Tab to toggle split or replace if needed
4. press Enter / digit / Shift+digit / Shift+Enter / Esc
```

> One-shot: `prefix+q` → `c` → `digit` selects that region and runs this action immediately (see [prefix+q](show-regions-en.md)).

**First press**: if there is no active layout, `prefix+c` does not open the picker; it loads the first currently available live layout and shows `split_bootstrap_press_again` ("Layout placed — press again to split"). Press `prefix+c` again once the layout exists to open the picker. If no live layout is available, it only shows `split_no_layout`.

On macOS, after the quiesce, layout, target-leaf, and app preconditions pass, and before opening the app picker, gmux settles the target region's display back to its home desktop (a display already home is skipped; in shared-Spaces mode the group is switched once). If settling fails, it shows the home-desktop failure toast and aborts without opening the picker. If the picker is opened and then canceled or times out, the target display already settled home stays home. Precondition failures such as no available layout, a snapshot scene without a live layout, no apps, or a non-leaf target do not trigger a switch; the first-press bootstrap that loads the first available layout when no layout is active follows the normal layout-switch rules when applying that layout.

---

## What if no region is selected

`prefix+c` does **not** fall back to region 0 when there is no selected_region; it uses the "default split target":

- Among the current layout's visible leaves: prefer the largest leaf on the default display; on equal area, pick the larger region number; if the default display has no leaves, apply the same rule across all visible leaves.
- Default display = the first display of the first profile in the display scene that has "Treat the first display as the default" ticked and exactly matches the current physical displays (on the Free tier, only the first single-display profile participates); if none matches, fall back to the OS primary display (`displays[0]`).

So in single-display, single-app scenarios, just press `prefix+c` to add an app on top of the primary display's layout — no need to select a region first.

---

## App picker popover

The picker is part of the full-screen OSD overlay on the target display (click-through on Windows). The panel does **not** anchor above the region or flip up/down; it is centered on the target region: on Windows, when the region is at least `400 × DPI scale` in both width and height it is centered on the region, otherwise on the display's work area, and it is always clamped inside the work area; on macOS it is centered directly on the region rectangle.

Each row shows the app icon + name; apps with open windows show a window-count badge (`N win`) on the right, and rows with zero windows are greyed out. The panel shows at most the first 10 rows and displays a remaining-count hint (`… N more — type to narrow`) when there are more; when nothing matches it shows "No match — Esc to cancel". The top of the panel shows the current mode and the target's app name and window title centered (`Split「app-title」` / `Replace「app-title」`, whichever is present when only one exists, just the mode word when neither does, with `· Locked` when locked), and the target region is outlined with the same golden border as a selected region in `prefix+q`. The title row shows the total app count, switching to `› query_   hits/total` once you type a query; the bottom hint shows `Tab switch mode …` when Tab toggling is available.

**Split and replace modes**:

- The default mode comes from `[hotkey].split_default_mode`: `split` (default) or `replace`; the Settings → "App picker default mode" control also switches it.
- When the target leaf is splittable and the mode is not locked, `Tab` temporarily toggles between split and replace for this picker session only.
- If the target leaf cannot meet the minimum split size (when width ≥ height, require `width / 2 ≥ 100` and `height ≥ 100`; when height > width, require `width ≥ 100` and `height / 2 ≥ 100`, in pixels), the action is not rejected: the picker opens as usual, but the mode is forced to replace and locked, and `Tab` does nothing.

### Selection methods

| Input | Action |
|---|---|
| Letters `a`–`z` | Append to the search query (live filter; case-insensitive contiguous substring match on the app key or display name; names containing Chinese also match contiguous full-pinyin and pinyin-initial substrings) |
| Space / US punctuation | Windows only: appends the character to the query (Shift yields the shifted symbol; `/` excluded); on macOS cancels the picker |
| `Backspace` | Delete the last character of the query |
| Digits `0`–`9` | Pick via the dynamically assigned leading `[d]`; if a digit maps to multiple apps, append it to the query to keep filtering; invalid digits are ignored |
| `Shift + digit` | For an item directly selected by a leading `[d]`, **force-launch a new window**; when the digit extends the filter or is invalid, behaves like the unshifted digit |
| `Enter` | Pick the **first item in the visible list**; with no matches, close the picker and show a toast |
| `Shift + Enter` | Windows: pick the first item and **force-launch a new window**; macOS: same as `Enter` (no forced launch) |
| `Tab` | Split picker: toggle split ↔ replace when splittable and unlocked; ignored when replace is locked or in the open picker |
| `Esc` | Cancel; close the popover without changes |
| Other keys | Windows: silently swallowed (no cancel, no timeout reset); macOS: cancels the picker |
| Mouse click | Never selects a row: on Windows the overlay is click-through to the window below; on macOS a click cancels the picker |

> Digits are **not fixed to list positions 0 / 1 / …**; the engine assigns them dynamically for the current query, and only items showing a leading `[d]` can be picked directly by digit:
>
> - If the app's key or display name has digit `d` immediately after the current query (or as its first character when the query is empty), the app belongs to digit group `d`. Group of 1 app → pressing `d` picks it directly; group of multiple apps → pressing `d` appends the digit to the query to keep filtering (for example under `vs`, `vs2019` and `vs2022` share digit `2`, so pressing `2` makes the query `vs2`); empty group → the digit is invalid.
> - Apps not in any digit group take the remaining free digits in list order; once all 10 digits are used, the remaining items have no digit prefix.
> - The panel draws at most the first 10 rows and shows a remaining-count hint when there are more; items without a digit prefix can still be filtered by typing or picked with Enter.

### Default behavior: reuse vs. launch new

- Unshifted selections: prefer reusing a window of the app that is **not currently in the layout** (excluding windows occupied by any visible leaf of the current layout), choosing the most recently used free window by MRU; if no free window exists — even if the app is running but all its windows are in the layout — launch a new instance.
- `Shift + digit` (for a directly selected leading digit) or Windows `Shift + Enter`: skip reuse and **force-launch a new window**.
- If launching fails, times out, or is blocked by the system (no new window found), the commit is silently abandoned (logged only), with no layout change and no toast.
- The engine **never closes** existing windows; reuse only picks windows not occupied by the layout, and falls back to launching instead of pulling windows from other regions or using occupied windows.

---

## Rejection conditions

Under the following, `prefix+c` does not execute or does not open the picker (silent toast text is shown when `silent_op_toast` is enabled). All of these rejections happen before settling the home desktop, so no desktop switch occurs (exception: the bootstrap that loads the first layout when no layout is active follows the normal layout-switch rules):

| Situation | Toast / behavior |
|---|---|
| Current snapshot scene has no live layout (for example right after a reset before it is rebuilt) | Silently does nothing (log only) |
| No current layout and no available live layout | `split_no_layout` |
| No current layout, but an available layout exists | Picker does not open; loads the first available layout and shows `split_bootstrap_press_again`; press again to split (applying that layout follows the normal layout-switch rules) |
| Selected region is not a leaf (already split into an internal node or missing) | `split_not_leaf` |
| Target region is too small to split | Not rejected: picker opens as usual, mode forced to replace with `Tab` locked |
| No registered apps in the config | `split_no_apps` |
| On macOS, the target region's display cannot be settled to its home desktop (missing or disabled "Switch to Desktop N" shortcut, unavailable desktop, or topology mismatch) | Shows the home-desktop failure toast directly ("Desktop {n} shortcut required" when the shortcut is missing or disabled, otherwise "Cannot return to the target display’s desktop"); does not open the app picker |
| Pressed Enter when the search filter has no matches | Closes the picker, shows `split_no_match` (with the query), clears the query |
| Race with a layout switch at commit, no window acquired / launch failed, layout write-back failed | Silently abandoned (logged only); layout unchanged |

---

## Timing parameters

| Parameter | Default | Settings location |
|---|---|---|
| Popover timeout | `10000 ms` | `[hotkey].picker_timeout_ms` (config file only; minimum 500 ms, macOS maximum 10000 ms) |

> Timing starts when the picker opens. Characters that can be entered into the search box, `Backspace`, `Tab`, and digits that append to the filter or are invalid each **reset the timer**. A direct digit pick, `Enter`, or `Esc` ends the session; an idle timeout closes it automatically (equivalent to cancel, no layout change). On Windows, unrecognized keys are swallowed without resetting the timer; on macOS, unlisted keys cancel the picker.

---

## After the popover closes

- App picked (digit / Enter) → executes immediately in the current mode:
  - **Split**: cuts the original region into two halves along its longer dimension (left/right when width ≥ height, otherwise top/bottom). The original region becomes an internal node; the left/top child inherits the original window, app, and args, and the right/bottom child receives the new app's window. The parent's old slot record is cleared, and the two new regions use the two smallest unused ids (which may reuse released ids); each window moves to its region, selection moves to the right/bottom child (the side holding the new app), and OS foreground focus stays on the original window (last activated). Acquiring the new window follows the reuse / launch rules above.
  - **Replace**: replaces the target region's window in place. The region id, rectangle, display, and layout tree stay unchanged; the region's old args and native-fullscreen flag are cleared; the **old window is not closed or moved**, keeping its geometry. The new window is placed into the original region rectangle and activated; if the region was in a fullscreen state, the new window is placed fullscreen via maximize + layer. Selection stays on the same region, slot memory drops the old record and records the new window, and that binding's cycle session is cleared.
- Cancel / timeout → no region or window is modified; however, a target display already settled to its home desktop before the picker opened stays home and is not rolled back.
- Scene changed before commit, no window acquired or launch failed, layout write-back failed → silently abandoned; layout unchanged.

---

## Undoing a split

Both split and replace are real layout changes (live state) and **do not write back to TOML**. To undo:

- `prefix+r` (restore): re-applies the current layout per TOML; all split and replace changes are discarded.
- Switching to another binding and back: the live state is reset by the binding's variant (split and replace changes are lost too).

If you want the post-split shape to be a permanent layout, edit that binding's variant on the Layouts page and add the new app as a new region.
