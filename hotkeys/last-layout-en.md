---
title: prefix+l — Jump to last layout
---

# prefix+l — Jump to the last layout you used

> **Language** · [中文](last-layout-zh.md) · **English** · [日本語](last-layout-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+l` jumps to the **most recently triggered** layout (not "the previous one in the list" — the previous one in your access history).

> Default chord: `l` · Config key: `last_layout` · Change in Settings → Hotkeys → Layout navigation

---

## How it differs from next/prev

| Action | Example behavior |
|---|---|
| `prefix+n` | List is [A, B, C], current is A: n → B; n → C; n → A |
| `prefix+l` | You visited A → B → A → C → A, current is A: l → C; l → A; l → C |

`prefix+l` toggles between the two most recent layouts or snapshots; switching to a third layout updates the return target.

---

## How "the last one" is tracked

The engine records the **current and previous layout**, each of which may be a configured layout or a snapshot:

- Successfully switching to a different layout makes the old current layout the previous one.
- `prefix+l` switches to that previous layout and makes the old current layout the new return target.
- Repeated presses bounce between the two most recent layouts or snapshots. Temporary tiling scenes do not enter this pair of history entries.

Events that record into history:

- `prefix+<key>` direct trigger.
- `prefix+w` selection confirmed with Enter.
- `prefix+n / p / l` themselves.
- A successful `prefix+s` save (the new snapshot immediately becomes current).

Events that **do not** record into history:

- `prefix+r` (restore — re-applying doesn't count as a switch).
- `prefix+w` cancellation (Esc / mouse / timeout).
- Failed / silently dropped triggers.

---

## Rejection conditions

| Situation | Behavior |
|---|---|
| Nothing visited yet (first launch / only one layout ever triggered) | Warn, silent |
| The "last one" doesn't match the current display set (after hot-plug) | Warn, silent |
| The "last one" is locked under the free tier | Warn, silent |
