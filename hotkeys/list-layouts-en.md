---
title: prefix+w — List all layouts
---

# prefix+w — List layouts and pick one

> **Language** · [中文](list-layouts-zh.md) · **English** · [日本語](list-layouts-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+w` opens a centered grid OSD listing the configured layouts available for the current display set plus every in-memory snapshot; browse with hjkl and confirm with Enter. Every fresh open clears the previous query and search sub-state, starting again from the full list in Recently used order.

The list also includes [saved snapshots](save-layout-en.md): their cards are labelled `.s1`, `.s2`, …, they have no direct binding key, and their detail view shows the Snapshot profile and variant `#0`. Snapshots live only in process memory and are lost on restart; press `x` in navigation mode to delete one. Restoring a snapshot: the first entry matches against the saved snapshot, moves saved windows that still match, and builds an in-memory live layout, launching no apps and leaving windows outside the snapshot untouched; windows that were closed, are on another desktop, or whose saved display is gone are skipped. Re-entry (the live layout still exists) reapplies the live layout without re-matching; missing or closed windows stay as empty slots with no automatic refill. Region actions are available after entry (`prefix+q / z / e / c / x / d / g / f`); adjustments live in the in-memory scene, and only `prefix+r` resets them to the saved snapshot. If at least one window is placed and the restore is not canceled, the snapshot becomes the current layout and is written to history and the recently-used record. If zero windows are placed and the restore is not canceled, a "No restorable windows" toast appears and the current layout and history stay unchanged. If the restore is canceled, it stays silent and leaves the current layout unchanged.

> Default chord: `w` · Config key: `list_layouts` · Change in Settings → Hotkeys → Layout navigation

---

## Which display the OSD shows on

- On open, the anchor display is chosen in this order: the display containing the foreground focused window → the display under the cursor → the default display. Out-of-range display indices are ignored.
- Default-display rules:
  1. Profiles are checked in config-file order. Paid/trial builds consider every profile; Free considers only the "effective profile", i.e. the first single-display profile in config-file order. If there is no single-display profile, there are no candidates.
  2. A profile must have "Use first display as default" enabled (a follower profile inherits this setting from its source profile) and must match the current physical displays precisely (same count and all matched; a subset match does not qualify).
  3. For the first qualifying profile, take the first display in its list, locate it among the current displays by EDID and orientation, and use it as the default display. If that display is absent, skip the profile.
  4. If no profile qualifies, fall back to the first display in the display list; both Windows and macOS enumerate the primary display first.
- The anchor display is resolved only once when the session opens and stays fixed for the whole session (searching, typing, sorting, moving the cursor, or moving the mouse); only a new open picks it again.
- The panel is centered in the anchor display's work area, with width and height each 75% of the work area. UI scale is DPI/96 on Windows and 1.0 on macOS.
- The OSD auto-closes after the effective timeout; the default is 30 seconds, and the setting location and allowed range are in "Timing parameters". With no visible layouts, only a log entry is written and no OSD appears; if the display list is empty or the session fails to build, no OSD appears and no input session is entered either.

---

## Browsing: hjkl moves the cursor

The top-left header shows `▦ · {n} layouts · {sort}`; whenever the query is non-empty (including a committed query that still filters the list), it becomes `▦ · {n} / {total} layouts · {sort}`. The sort label is "Recently used" or "Original order". In Scroll mode the right side shows a 1-based `cursor / total`; FitAll hides it.

A card header is `[key] description`; an item with no binding key (such as snapshot `.s1`) shows only the description. The thumbnail draws at most two displays; with more displays, a `+N` badge appears at bottom right (`N = display count - 2`). The current layout and the cursor have separate highlight borders and can appear together. Windows in a snapshot that cannot be restored are marked missing on the thumbnail with a hatch/dimmed icon and an amber badge. Missing status is captured once per session from the snapshot's saved windows when the OSD opens and reused across search and sort; if the window list cannot be accessed at open, all windows are treated as restorable and none are falsely marked missing. Deleted snapshots disappear from the list. Thumbnails for configured layouts and snapshots that have a live layout are drawn from the live placement (a `prefix+z` temporary-fullscreen window is drawn as a translucent cover over its display); a snapshot without a live layout is drawn from its saved geometry.

The grid has two modes:

- **FitAll**: item count does not exceed the capacity computed from minimum `200×150` cells (scaled by UI scale), using the grid with detail hidden. Cells stretch to fill the available area, capped at `360×270` each (scaled).
- **Scroll**: item count exceeds capacity. Columns and cell size are fixed; only the viewport scrolls vertically, keeping 1 row of scrolloff above and below the cursor, with a scrollbar track and thumb on the right. There is no line wrapping and no paging.

hjkl moves one step on the fixed-column grid and does not wrap:

| Key | Action |
|---|---|
| `h` | Cursor left; stays put in the leftmost column |
| `l` | Cursor right; stays put in the rightmost column or at the end of the last row |
| `k` | Cursor up; stays put in the first row |
| `j` | Cursor down; if the cell directly below is empty but another row exists (ragged last row), jump to the last item; otherwise stay put |
| `Space` | Toggle the detail view (see below) |
| `Tab` | Toggle Recently used / Original order (see "OSD ordering") |
| `x` | In navigation mode, delete the in-memory snapshot under the cursor; a no-op on configured layouts or an empty list, with the OSD staying open. In search input mode, types the character `x` |
| `Enter` | Confirm the layout under the cursor; on an empty list, only re-arms the timer and stays open (see "Confirm and cancel") |
| `Esc` | Cancel and close the OSD |
| `/` | Enter search mode; a no-op on an empty list |
| **Mouse left/middle/right click** | The click is not swallowed and still reaches the window underneath. In navigation mode it cancels and closes the OSD; in search input mode it acts like `Esc`, only discarding the query and staying open (see "Search mode") |

Footer hints:

- Navigation mode: `hjkl move · Space details · Tab sort · / search · Enter confirm · Esc cancel`; when detail is expanded, `Space details` becomes `Space collapse`; when the cursor is on a snapshot, `· x delete snapshot` is inserted.
- Search mode: `› {query}_   {n}/{total}  ·  Enter/Space navigate · Tab sort · Esc clear`.
- Empty navigation list (for example after deleting every snapshot): `Tab sort · Esc close`.

When a filter matches nothing, the grid shows "No matching layouts".

Except for navigation-mode `Enter` / `Esc`, which close the OSD, every recognized non-terminal key resets the full auto-close countdown, including moving against a boundary, pressing `x` on a configured layout, hjkl/Space/`/` on an empty list, `Tab`, `/`, and search-mode typing, Backspace, Space, commit, discard, and mouse click—even when they cause no effective change. Unrecognized keys are swallowed (not forwarded to other windows), but they change no state and do not reset the countdown. See "Timing parameters".

---

## Detail view (Space toggles it)

A card thumbnail can show at most two displays, so the automatic expansion criterion is only **whether the display count is greater than 2**—independent of the number of windows/apps or layout complexity. The detail visibility state is the XOR of "auto (display count > 2)" and "manual flip": `detail_visible = auto XOR manual_flip`.

- On a non-overflow layout (1–2 displays), detail is collapsed by default; press `Space` to force it open.
- On an overflow layout (3+ displays), detail is expanded by default; press `Space` to force it collapsed.
- The detail area sits at the bottom of the panel. When expanded, the grid shrinks to roughly the top 65% and detail takes roughly the bottom 35%, with a small scaled gap between them.
- Pressing hjkl always resets manual flip back to auto, even if the cursor is at a boundary and does not actually move. Entering search, typing/Backspace/inserting a space, committing or discarding search, and clicking the mouse in search also reset the cursor and manual flip. `Tab` sorting preserves the selected card, manual flip/detail state, query, search state, and anchor display. Deleting a snapshot preserves the current detail visibility and recomputes manual flip for the new card, so the next `Space` always changes the detail state.

Detail contents:

- **Title**: with a binding key, `[key] description (prefix+key)`; without one (such as a snapshot), only the description.
- **Meta**: `variant #{idx} · {profile} · {n} displays`. An empty profile name displays `fallback`. A snapshot shows the Snapshot profile, variant `#0`, and has no slot names.
- **One column per display**, ordered by global display index. A column heading is `{display name or Display {idx}} · {w}×{h}:`, followed by that display's thumbnail and region rows; a display with no configured name uses "Display {idx}".
- **Region row**: `app — slot`; a full-display maximize category shows `app — maximize`. Snapshots have no slots, so they show only the app name. A missing window's row is dimmed and ends with a "Window closed" pill.
- If the display columns do not fit, the last column becomes the overflow notice `... and {n} more displays`, where `{n}` is the number of omitted displays. If a column runs out of vertical space, it ends with `... and more`.

Missing status is captured only once when the session opens: a window that is closed, on another desktop, or whose saved display no longer exists is considered missing. If window information cannot be accessed at open, everything is treated as restorable and nothing is falsely marked. Search, sort, and returning to browsing all reuse that capture.

---

## Search mode (`/` enters it)

Press `/` while the navigation list is non-empty to enter search input mode; on an empty list `/` is a no-op. If a query was retained from the last commit, pressing `/` again reopens it for editing. Entering search resets the cursor and manual flip: the cursor returns to the current layout if it still matches, otherwise to the first item; manual flip resets to auto.

Matching rules:

- The query is matched independently against the layout's **description** or **any region's app name**; fields are matched separately, never concatenated.
- Literal matching is a case-insensitive contiguous substring; an empty query matches everything.
- When a field contains Han characters, it additionally supports contiguous full-pinyin substrings or contiguous pinyin-initial substrings; each Han character uses only its primary reading. Japanese kanji reuse Chinese pinyin readings. Pinyin matching only adds hits and never excludes literal hits.
- Fields with no Han characters match literally only; non-contiguous pinyin (such as initials skipping characters) does not match.

Input grammar targets a US keyboard only, uses no IME, and cannot type CJK characters directly:

- Letters `a`–`z`: Shift still produces the lowercase letter.
- Digits `0`–`9`; with Shift they produce `)!@#$%^&*(`.
- Punctuation and its Shift forms: `;` / `:`, `=` / `+`, `,` / `<`, `-` / `_`, `.` / `>`, backtick / `~`, `[` / `{`, `\` / `|`, `]` / `}`, `'` / `"`.
- Space is handled separately (below); `/` is reserved for entering search, including Shift+`/`, so it cannot be typed (and therefore `?` cannot be typed either). Other keys produce no character.

Key behavior:

- Typing a character immediately appends it to the query and rebuilds the filtered grid; `Backspace` removes the last character. After every character or Backspace, the cursor returns to the current layout if it still matches (otherwise the first item), and manual flip resets.
- `Space`: if the query is empty, ignore it. Otherwise test the match count for `current query + space`: if non-zero, insert the space and keep filtering; if zero, act as `Enter` (do not insert the space).
- `Enter`: if the current filtered result is non-empty, leave search input mode, keep the query and filtered result, and return to grid browsing; the cursor returns to the current layout if it still matches (otherwise the first item), and manual flip resets. If the current result is empty, do nothing and stay in search mode.
- `Esc`: discard the query, leave search input mode, restore the full list, and keep the OSD open; the cursor returns to the current layout (otherwise the first item), and manual flip resets.
- `Tab`: toggles sorting in both search and navigation modes, preserving the current card, query, search state, detail/manual flip, and anchor display; it also works on an empty navigation list.
- Mouse click (left/middle/right): acts like `Esc` in search mode—discards the query, restores the full list, and stays open; the click is not swallowed and still reaches the window underneath.
- In search input mode, `x` is an ordinary query character and does not delete a snapshot. Unrecognized keys are swallowed, change no state, and do not reset the countdown.

While searching, the footer shows `› {query}_   {n}/{total}  ·  Enter/Space navigate · Tab sort · Esc clear`. After commit, the query is still retained and the list still filtered; the header count still shows `{n} / {total}`, while the footer returns to the navigation hint.

---

## Confirm and cancel

- **`Enter` (non-empty navigation list)**: closes the OSD, clears the query and session state, and applies the selected layout through the same submission path as a direct `prefix+<key>`; it exits any temporary scene first. On Windows, a configured layout is recorded as current layout/history when the placement round finishes; on macOS it is recorded only if at least one window placement is confirmed, otherwise the previous assignments are restored and current layout/history stay unchanged. Snapshots behave as described in the intro: the first entry matches against the saved snapshot and re-entry reapplies the live layout; only placing at least one window without cancellation makes the snapshot current and writes history and recent usage; zero placement without cancellation shows the "No restorable windows" toast; cancellation is silent and leaves everything unchanged; a preparation failure before restore shows its own toast and aborts the restore.
- **`Enter` (empty navigation list)**: does not close the OSD or submit anything; it starts a fresh full timeout. If re-entering input mode fails, the OSD is closed and state cleared so a panel cannot be left with no way to dismiss it.
- **`Esc` (navigation mode)**: cancels and closes the OSD, clearing the query and session state; writes no history and does not leave a temporary scene.
- **Mouse click (navigation mode)**: same as `Esc`—cancels and closes the OSD; the click is not swallowed.
- **Timeout**: cancels and closes the OSD; writes no history and does not leave a temporary scene. A timeout while in search mode closes the whole OSD, not just the query.
- **Search-mode `Esc` / mouse click**: only discards the query and returns to the full list, keeping the OSD open; this is not a cancel.

### Deleting an in-memory snapshot (navigation-mode `x`)

- Effective only in navigation mode with the cursor on a snapshot; a no-op on configured layouts, an empty list, or in search input mode (where `x` types text). The OSD stays open, and the key is non-terminal, so it resets the countdown.
- Deletion removes the snapshot from the in-process snapshot store, compiled layouts, layout history, recent-usage record, and that snapshot's selected-region, fullscreen, slot, live-layout, and cycle-session state; it closes or moves no windows.
- It does not cancel an in-flight restore; if deletion lands just before restore completion, the restore will not write the deleted snapshot back into history or recent usage.
- The cursor stays at the same index (the next card); deleting the last card clamps it to the new last card. Current detail visibility is preserved, while manual flip is recomputed for the new card so the next `Space` changes the detail state.
- After the last card is deleted, the navigation list becomes empty and the footer changes to `Tab sort · Esc close`; hjkl, `Space`, and `/` are no-ops, `Tab` still toggles sorting, `Esc` closes the OSD, `Enter` only re-arms the timer and stays open, and a mouse click still cancels and closes as in navigation mode.

---

## Layouts that won't appear

The OSD lists configured layouts whose variants match the current display set and tier, plus **all in-process snapshots**. The following will not appear:

- Configured layouts with no variant matching the currently connected physical displays. In Free, a variant's profile must also be the "effective profile" (the first single-display profile in config-file order); with no single-display profile, no configured layouts match.
- Configured bindings locked in Free: in config-file binding order (with follower-profile variants participating in matching), configured bindings from the 10th onward are locked. The index is allocated before display matching, so an earlier binding that is skipped as unmatched still consumes a slot; reserved-prefix temporary-scene/snapshot IDs in config are skipped with a warning and consume no slot. Paid/trial builds impose no lock.
- Temporary scene layouts produced by `prefix+a` (group windows by app and tile) or `prefix+t` (tile recent windows): they use reserved IDs and never enter the list.
- Snapshots are not subject to the Free lock or count limit and do not consume configured-binding indices; they are always appended after configured layouts regardless of whether their saved displays still exist. Missing windows or nonexistent displays do not remove a snapshot from the list; they are marked missing on the thumbnail and in detail instead.

Refusals:

- If there are neither visible configured layouts nor snapshots, only a warning is logged; no OSD appears and no input session is entered.
- If the display list is empty or building the panel data fails, no OSD appears and no input session is entered either.
- Every fresh open first clears any leftover query and exits search input mode, so it never resumes from the previous filter.

---

## OSD ordering

- Every fresh open starts in "Recently used" order; pressing `Tab` toggles only for the current session, is not saved on close, and the next open returns to Recently used. Sorting also does not change the `prefix+n/p` cycle order.
- **Recently used**: layouts present in the recent-usage record that are still visible come first, most recent first; the rest keep their original order. Recent usage for configured layouts is persisted to `layout_usage.json`; snapshot IDs stay only in this process's memory and are stripped before writing to disk. Successfully switching to a configured layout or restoring a snapshot updates recent usage; a newly saved snapshot immediately becomes the current layout and enters the recent record.
- **Original order**: configured layouts follow their visible config/follower-expanded order, followed by all snapshots in creation order.
- `Tab` works in navigation mode, search mode, and on an empty navigation list; toggling preserves the selected card, detail/manual flip, query, search state, and anchor display.

---

## Relationship to other actions

- Confirming a configured layout via `prefix+w → Enter` follows the same submission and placement path as a direct `prefix+<key>`; it exits any temporary scene first. On success it becomes the current layout and can be jumped back to with `prefix+l`. History timing differs by platform: Windows records it when the placement round finishes; macOS records it only when at least one window placement is confirmed, and zero confirmations restore the old assignments without updating current layout/history.
- Snapshots use a separate restore path: the first entry matches against the saved snapshot and builds the live layout, while re-entry reapplies the live layout; no apps are launched, and non-snapshot windows are untouched; current layout, history, and recent usage are updated only when at least one window is placed and the restore is not canceled; zero placement without cancellation shows "No restorable windows"; cancellation is silent and leaves everything unchanged. Region actions are available after entry; adjustments live in the in-memory scene and `prefix+r` resets them to the saved snapshot.
- Cancellation (navigation-mode `Esc`, navigation-mode mouse click, timeout) writes no history and does not leave a temporary scene. Search-mode `Esc` and mouse click only discard the query and keep the OSD open; they are not cancellations.
- Temporary scenes are created by `prefix+a` tiling by app and `prefix+t` tiling recent windows, and do not appear in the `prefix+w` list. Confirming any configured layout or snapshot exits the temporary scene first and then applies the selection; canceling keeps the temporary scene.
- Mouse clicks are never swallowed on Windows or macOS and still reach the window at the click position; observable behavior is the same (navigation mode closes, search mode discards the query).
- Foreground-change difference: macOS picker phases (including the layout list) are completely exempt from app-activation auto-cancel; Windows picker phases ignore ordinary foreground changes, but still cancel if the new foreground window is higher-integrity/unmanageable (UIPI blocks hook input); gmux's own OSD windows are ignored.
- These external events abort the layout-list session: config reload, display hot-plug, an actual work-area/bounds change, or a licensing tier change. Aborting closes the OSD, exits search input mode, and clears the query and session state. On Windows, a work-area notification with no actual work-area/bounds change does nothing.

---

## Timing parameters

| Parameter | Default | Settings location |
|---|---|---|
| OSD auto-close time | `30000 ms` | Settings → Hotkeys → Advanced → `LAYOUT LIST OSD duration` (`layout_list_timeout_ms`; description: "Maximum display time for the OSD after pressing list_layouts") |

- The Settings UI allows a minimum of `2000 ms`; backend validation also rejects values below `2000 ms`.
- If a smaller value is edited directly into the config file, runtime clamps it to at least `500 ms`; macOS clamps runtime values to at most `10000 ms`, while Windows has no upper bound (it uses the configured value).
- Every new session starts with the full effective timeout. Except for terminal keys such as navigation-mode `Enter` / `Esc`, every recognized non-terminal key resets the countdown to the full effective timeout, including boundary hjkl, `x` on a configured layout, hjkl/`Space`/`/` on an empty list, `Tab`, `/`, search-mode typing/Backspace/Space/`Enter` commit/`Esc` discard, and search-mode mouse click. Unrecognized keys are swallowed without resetting the countdown.
- In navigation mode, `Enter` or `Esc` closes a non-empty list immediately; on an empty list, `Enter` re-enters input mode with a full timeout (closing on failure); a search-mode timeout cancels and closes the whole OSD.
- The same field also controls the auto-close time of the `prefix+a` app-list OSD.
