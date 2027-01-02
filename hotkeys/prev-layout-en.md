---
title: prefix+p — Previous layout
---

# prefix+p — Switch to the previous layout

> **Language** · [中文](prev-layout-zh.md) · **English** · [日本語](prev-layout-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+p` is the reverse of [`prefix+n`](next-layout-en.md): it walks one step backward through the same available layout sequence.

The sequence contains configured layouts followed by in-memory snapshots in save order. If the current layout is absent from the list (including when the current layout is a temporary layout), `prefix+p` starts at the last item.

> Default chord: `p` · Config key: `prev_layout` · Change in Settings → Hotkeys → Layout navigation

---

## Behavior

- The list scope, ordering, filtering, one-item, and snapshot rules are the same as `prefix+n`: configured layouts with a variant matching the current displays and visible under the current tier come first in left-column order, followed by in-memory snapshots in save order (`.s1`, `.s2`, …, where an empty capture still consumes a number); snapshots are not filtered by current displays, do not count against the configured-layout limit, and are never Free-locked.
- The first item wraps backward to the last item (reverse cycle); if the current layout is absent (including when the current layout is a temporary layout), it starts at the last item. The current position comes from the most recently recorded current layout (or, on macOS, a submitted layout whose round is still in flight). Temporary scenes are not in the `n / p` sequence; they are recorded in the two-slot `prefix+l` history, and once navigation leaves one, it becomes the previous scene and can be returned to with `prefix+l`.
- With a one-item list, it selects and re-applies that item.
- Every step requires pressing the complete sequence `prefix+p` again: the prefix session ends after one chord key, so `prefix+p p p …` does not walk step by step; there is no repeat/cycle session, and `cycle_timeout_ms` does not apply (it is used only for `cycle_region` window cycling within a region).
- Platform differences match `prefix+n`: Windows applies synchronously and records history when a configured layout completes normally; on macOS (with the placement worker) submissions are queued asynchronously, an unfinished submission serves as the current position for the next step, and committed history updates only on a successful submission (on macOS a configured layout needs at least one confirmed window assignment; a snapshot on either platform needs to be uncanceled and place at least one window). A normal successful switch shows no extra OSD or toast.
- Rejection conditions match `prefix+n`: when the available sequence is empty it writes a warn log and, by default, shows `step_no_layout` ("No live layout", at most once per 3 seconds, controlled by the silent-operation hint); if the selected snapshot has no restorable windows, it shows `snapshot_no_windows` and leaves the current layout and history unchanged.

---

## Relationship to next_layout

`prefix+n` and `prefix+p` go together: if you overshoot with `prefix+n`, press `prefix+p` to back up one.

If you only ever toggle between 2 layouts, [`prefix+l`](last-layout-en.md) is more ergonomic than `n/p` — you don't need to count steps.

---

See [the prefix+n doc](next-layout-en.md) for details.
