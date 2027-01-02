---
title: prefix+l — Jump to last layout
---

# prefix+l — Jump to the last layout you used

> **Language** · [中文](last-layout-zh.md) · **English** · [日本語](last-layout-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+l` jumps to the **last successfully recorded layout, snapshot, or temporary scene** (not "the previous one in the list" — the previous one in your access history), toggling between the current and previous history slots.

> Default chord: `l` · Config key: `last_layout` · Change in Settings → Hotkeys → Layout navigation

---

## How it differs from next/prev

| Action | Example behavior |
|---|---|
| `prefix+n` | List is [A, B, C], current is A: n → B; n → C; n → A |
| `prefix+l` | You visited A → B → A → C → A, current is A: l → C; l → A; l → C |

`prefix+l` toggles between the two most recently recorded layouts, snapshots, or temporary scenes; switching to a third scene updates the return target. It does not step one item along the `n/p` sequence.

---

## How "the last one" is tracked

The engine maintains two history slots — **current layout** and **previous layout** — each of which may be a configured layout, a snapshot, or a temporary scene produced by `prefix+a` / `prefix+u` / `prefix+t` tiling. On normal switches, only a successfully submitted and recorded new scene changes these slots (deleting a snapshot has separate cleanup rules, below):

- Successfully switching to a **different** scene makes the old current scene the previous one.
- Consecutively recording the same scene leaves history unchanged (both current and return target stay as they are).
- `prefix+l` switches to the previous scene and makes the old current scene the new return target.
- Repeated presses bounce between the two most recent scenes.
- Entering a temporary scene (a successful tiling) makes it the current scene and the scene you came from the previous one; `prefix+l` inside the temporary scene returns to the scene before it (the temporary scene is suspended and kept as the previous scene), and pressing it again comes back.
- Tiling a new temporary scene from inside a temporary scene makes the old one the previous scene like any other scene; it stays reachable with `prefix+l` until it is evicted from these two slots, at which point it is cleaned up along with its state. A temporary scene is kept only while referenced by these two slots or the active scene; after eviction, a reset (display topology change, config reload, licensing-tier recompile), or process exit it no longer exists.
- Deleting a snapshot with `x` in `prefix+w` removes it from history: if it was the current layout, the current slot is cleared while the other slot stays; if it was the previous layout, the return target is cleared. A deleted snapshot therefore cannot be selected by `prefix+l` again.

Paths that write history (see the platform timing below for exact success conditions):

- `prefix+<key>` direct trigger.
- `prefix+w` selection confirmed with Enter (cancellation and snapshots with no restorable windows do not count).
- `prefix+n / p / l` themselves.
- A successful `prefix+s` save (the new snapshot immediately becomes current); an empty capture or failed save does not record. While a temporary scene is active, saving a snapshot does not change the history slots (see [`prefix+s`](save-layout-en.md)).
- `prefix+a` / `prefix+u` / `prefix+t` tiling that succeeds and finally installs a temporary scene.

Events that **do not** record into history:

- `prefix+r` (restore — re-applying uses the same id, so deduplication leaves history unchanged).
- `prefix+w` cancellation (Esc / mouse / timeout).
- Triggers that fail or are canceled before commit, silently dropped triggers, and snapshots with no restorable windows.
- Tiling attempts that fail, have no window (or no surviving window), or are canceled (no temporary scene is created); on macOS the provisional placeholder scene installed while a tile job places windows in the background is not recorded either — only a successful final install is.

Platform timing: Windows applies placement synchronously and records history when a configured layout completes normally, records a snapshot when uncanceled and at least one window was placed, and records a `prefix+a / u / t` temporary scene immediately on final install. On macOS builds with the placement worker, submissions are queued asynchronously: at submission time it stores pending current/previous targets for chained triggers, while committed history is updated only when the round submits successfully (a configured layout needs at least one confirmed window assignment; a snapshot is recorded when uncanceled and at least one window was placed). Rounds canceled or superseded before commit do not write history. On macOS the placeholder temporary scene installed while a tile job places windows in the background is not recorded; it is recorded when the job finishes and the final layout is installed (a canceled or failed job, or one that placed no window, leaves history unchanged). Before returning to a retained temporary scene, gmux first settles the displays that scene involves to their home desktops; if that fails it shows the home-desktop failure toast and abandons the return without changing state.

---

## Rejection conditions

A normal successful jump shows no extra message. In the following cases it writes only a warn log and shows no toast (regardless of the silent-operation hint setting):

| Situation | Behavior |
|---|---|
| There is no previous record different from the current layout yet (first launch, only the same layout ever triggered, or the return target was cleared/deleted) | Warn log only, silent |
| The previous layout is a configured layout that no longer matches the current display set (e.g. after a hot-plug) | Warn log only, silent |
| The previous layout is a configured layout locked under the free tier (from the 10th non-reserved binding in config order; unmatched bindings still consume an index) | Warn log only, silent |

When the previous layout is a snapshot, neither the "display mismatch" nor the "free-tier locked" rejection applies: even if a display it was saved on is gone, the snapshot remains in the available sequence. Restore skips windows on the missing display and restores the rest as usual; if no window can be placed, `snapshot_no_windows` is shown and the current layout and history stay unchanged.

When the previous scene is a temporary scene, neither the "display mismatch" nor the "free-tier locked" rejection applies either: as long as it is still retained in history, `prefix+l` returns to it and restores it exactly as you left it (splits / swaps / fullscreen / selection / slot memory); slots whose windows were closed stay empty and nothing is re-tiled. If the target temporary scene's state no longer exists (for example because it was cleaned up), it logs a warning and silently does not switch.
