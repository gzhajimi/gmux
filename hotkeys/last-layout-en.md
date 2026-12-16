---
title: prefix+l — Jump to last layout
---

# prefix+l — Jump to the last layout you used

> **Language** · [中文](last-layout-zh.md) · **English** · [日本語](last-layout-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+l` jumps to the **last successfully recorded layout or snapshot** (not "the previous one in the list" — the previous one in your access history), toggling between the current and previous history slots.

> Default chord: `l` · Config key: `last_layout` · Change in Settings → Hotkeys → Layout navigation

---

## How it differs from next/prev

| Action | Example behavior |
|---|---|
| `prefix+n` | List is [A, B, C], current is A: n → B; n → C; n → A |
| `prefix+l` | You visited A → B → A → C → A, current is A: l → C; l → A; l → C |

`prefix+l` toggles between the two most recently recorded layouts or snapshots; switching to a third layout updates the return target. It does not step one item along the `n/p` sequence.

---

## How "the last one" is tracked

The engine maintains two history slots — **current layout** and **previous layout** — each of which may be a configured layout or a snapshot. On normal switches, only a successfully submitted and recorded layout changes these slots (deleting a snapshot has separate cleanup rules, below):

- Successfully switching to a **different** layout makes the old current layout the previous one.
- Consecutively recording the same layout leaves history unchanged (both current and return target stay as they are).
- `prefix+l` switches to the previous layout and makes the old current layout the new return target.
- Repeated presses bounce between the two most recent layouts or snapshots.
- Temporary tiling scenes neither enter nor overwrite these two slots; triggering another layout leaves the temporary scene first.
- Deleting a snapshot with `x` in `prefix+w` removes it from history: if it was the current layout, the current slot is cleared while the other slot stays; if it was the previous layout, the return target is cleared. A deleted snapshot therefore cannot be selected by `prefix+l` again.

Paths that write history (see the platform timing below for exact success conditions):

- `prefix+<key>` direct trigger.
- `prefix+w` selection confirmed with Enter (cancellation and snapshots with no restorable windows do not count).
- `prefix+n / p / l` themselves.
- A successful `prefix+s` save (the new snapshot immediately becomes current); an empty capture or failed save does not record.

Events that **do not** record into history:

- `prefix+r` (restore — re-applying uses the same id, so deduplication leaves history unchanged).
- `prefix+w` cancellation (Esc / mouse / timeout).
- Triggers that fail or are canceled before commit, silently dropped triggers, and snapshots with no restorable windows.
- Temporary tiling scenes themselves (see above).

Platform timing: Windows applies placement synchronously and records history when a configured layout completes normally; a snapshot is recorded when uncanceled and at least one window was placed. On macOS builds with the placement worker, submissions are queued asynchronously: at submission time it stores pending current/previous targets for chained triggers, while committed history is updated only when the round submits successfully (a configured layout needs at least one confirmed window assignment; a snapshot is recorded when uncanceled and at least one window was placed). Rounds canceled or superseded before commit do not write history.

---

## Rejection conditions

A normal successful jump shows no extra message. In the following cases it writes only a warn log and shows no toast (regardless of the silent-operation hint setting):

| Situation | Behavior |
|---|---|
| There is no previous record different from the current layout yet (first launch, only the same layout ever triggered, or the return target was cleared/deleted) | Warn log only, silent |
| The previous layout is a configured layout that no longer matches the current display set (e.g. after a hot-plug) | Warn log only, silent |
| The previous layout is a configured layout locked under the free tier (from the 10th non-reserved binding in config order; unmatched bindings still consume an index) | Warn log only, silent |

When the previous layout is a snapshot, neither the "display mismatch" nor the "free-tier locked" rejection applies: even if a display it was saved on is gone, the snapshot remains in the available sequence. Restore skips windows on the missing display and restores the rest as usual; if no window can be placed, `snapshot_no_windows` is shown and the current layout and history stay unchanged.
