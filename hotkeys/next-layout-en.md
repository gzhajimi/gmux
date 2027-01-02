---
title: prefix+n — Next layout
---

# prefix+n — Switch to the next layout

> **Language** · [中文](next-layout-zh.md) · **English** · [日本語](next-layout-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+n` walks one step forward through the currently available layout sequence.

> Default chord: `n` · Config key: `next_layout` · Change in Settings → Hotkeys → Layout navigation

---

## What it cycles through

- Scope = configured layouts that have a variant matching the currently connected displays and are visible under the current license tier, plus all in-memory snapshots saved during this process run. Snapshots do not survive a restart and are not filtered by the current display set.
- Order = configured layouts in config-file / Layouts page left-column order, followed by snapshots in save order (labels `.s1`, `.s2`, …; an empty capture still consumes a sequence number, so numbering can have gaps).
- `prefix+w` defaults to most-recently-used order (recently used first, the rest in their original sequence order: config order, then snapshot save order); its display order does not change the `n/p` cycle. Snapshots remain available on Free, do not count against the configured-layout limit, and are never locked by the Free tier.
- Wraps from the tail back to the head; with a one-item list, it selects and re-applies that same item.
- If the current layout is not in the sequence (for example a configured layout stops matching after a hot-plug, the current snapshot was just deleted, or the current layout is a temporary layout), `prefix+n` starts from the first item. The current position comes from the most recently recorded current layout (or, on macOS, a submitted layout whose round is still in flight). Temporary scenes are not in the `n / p` sequence; they are recorded in the two-slot `prefix+l` history, and once navigation leaves one, it becomes the previous scene and can be returned to with `prefix+l`.
- Snapshots are not filtered by the current displays: a snapshot stays in the sequence even if a display it was saved on is gone, and those windows are skipped on restore. If no window can be placed, `snapshot_no_windows` is shown and the current layout and history stay unchanged.

---

## Layouts that are excluded

The following are **not** visited by `prefix+n`:

- Configured bindings with no variant matching the currently connected physical displays.
- Configured bindings locked under Free (from the 10th non-reserved binding in config order; earlier bindings whose variants do not match still consume an index). Snapshots do not count against this limit and are never locked.
- Temporary tiling scenes: they have no layout entry and are not in the sequence (they do take part in the `prefix+l` history; see [`prefix+l`](last-layout-en.md)).

---

## Trigger flow

Press the complete sequence `prefix+n`; no second key is needed after `n`, and every step requires pressing `prefix+n` again.

The prefix session ends immediately after one chord key and does not stay armed for further keys, so `prefix+n n n n …` does not walk step by step. There is no repeat/cycle session, and `cycle_timeout_ms` does not apply here (that timeout is used only for `cycle_region` window cycling within a region).

Each trigger advances one step from the current position and applies the target layout; with a one-item list it re-applies that item. A normal successful switch shows no extra OSD or toast.

Platform differences: Windows applies placement synchronously and records the current layout and history when a configured layout completes normally. On macOS builds with the placement worker, configured layouts and snapshots are queued to a background worker asynchronously, and a submission whose round has not finished is treated as the current position for the next step. Committed history is updated only on a successful submission: on macOS a configured layout needs at least one window assignment confirmed for the round (Windows records on normal completion), while a snapshot on either platform needs to be uncanceled and have placed at least one window. Rounds canceled or failed before commit do not write history; once a round finishes, committed history takes over.

---

## Difference from last_layout (`prefix+l`)

| Action | Semantics |
|---|---|
| `prefix+n` | Forward cycle: A → B → C → A → B → … |
| `prefix+p` | Reverse cycle: A → C → B → A → C → … |
| `prefix+l` | Toggle between the two most recently recorded layouts or snapshots (example A → B → A → B → …), not adjacent entries in the list |

The two systems don't conflict: `n/p` is good for "let me see what each layout looks like" browsing; `l` is good for bouncing between two frequently used layouts.

---

## Rejection conditions

| Situation | Behavior |
|---|---|
| Available sequence is empty (no configured layout matches the current displays and is visible under the tier, and there are no in-memory snapshots) | Writes a warn log; when the silent-operation hint is enabled (default), shows `step_no_layout` ("No live layout"), at most once per 3 seconds; when disabled, logs only |
| The selected snapshot has no restorable windows | Shows `snapshot_no_windows`; the current layout and history stay unchanged |
