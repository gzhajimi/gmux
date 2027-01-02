---
title: prefix+g — Focus region
---

# prefix+g — Focus the selected region

> **Language** · [中文](focus-region-zh.md) · **English** · [日本語](focus-region-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+g` jumps focus to the selected region's current window and also moves the mouse cursor onto that window's title bar. It does **not** place the window into the region's target rectangle, but before activating it restores the window state: it unminimizes the window; on Windows it also restores a maximized window to a normal window; on macOS it exits native fullscreen.

> **Snapshot scenes:** when a snapshot scene has a live layout (its in-memory scene), `prefix+g` works like an ordinary layout — it activates the selected live leaf's window; selecting an empty slot is silent (no window to focus). Without a live layout on the snapshot scene (for example right after a reset before it is rebuilt), the action is a no-op and only logs. See [Save a snapshot](save-layout-en.md).

> Default chord: `g` · Config key: `focus_region` · Change in Settings → Hotkey → Region operations

---

## Trigger flow

```
1. have a selection first (prefix+q N; without one it is silent — no region-0 fallback)
2. press prefix+g          ← restore and activate the target window; move the mouse to its title bar
```

> One-shot: `prefix+q` → `g` → `digit` selects that region and runs this action immediately (see [prefix+q](show-regions-en.md)).

Actual order: `restore_if_needed` (restores the window state described above) → `activate` (Windows: temporarily set TOPMOST then remove it, plus `SetForegroundWindow`; macOS: activate the app plus `AXRaise`) → move the mouse to the title bar → on macOS 14+ (and when the OS version cannot be parsed; skipped on macOS 13) verify focus: if the target app is not frontmost, reactivate it once (log a warning if it still is not); when the app's AX focused window does not match the target, set `AXMain`/`AXFocused` and call `AXRaise` again; a remaining mismatch is only logged as a warning → record the window as a recent use (updates the `prefix+t` recent list; Windows filters out shell windows and system shell processes, and targets that cannot be resolved are skipped).

On macOS, after the selected region and a valid target window are confirmed, and before restoring/activating, gmux settles the target region's display back to its home desktop (a display already home is skipped; in shared-Spaces mode the group is switched once). If settling fails, it shows the home-desktop failure toast and aborts without restoring, activating, moving the mouse, or recording a recent use. With no selected region, no remembered window in that slot, or a dead window, it silently returns before settling, so no desktop switch occurs.

Cursor position: on Windows, the horizontal center of the window rectangle at top + `SM_CYCAPTION / 2`, set with `SetCursorPos`; if reading the rectangle or setting the cursor fails, this action returns an error and skips the remaining steps (including focus verification and the recent-use record). On macOS, the horizontal center of the AX window frame at top + 12 pt, set with `CGWarpMouseCursorPosition`, always returning success; if the window cannot be resolved or its frame cannot be read, the cursor is not moved.

This also works in a temporary tile scene (opened with `prefix+a` / `prefix+t`): have a selection in that scene (for example via `prefix+q N` or by left-clicking a layout window), then press `prefix+g`.

---

## How it differs from other "jump focus" actions

| Action | Window placement / state | Fullscreen | Mouse position |
|---|---|---|---|
| `prefix+f` | Yes (moves the next candidate into the region) | Inherits the region's temporary fullscreen | Unchanged |
| `prefix+z` | Yes (fills the work area or restores) | Toggles temporary fullscreen | Unchanged |
| `prefix+g` | **Not placed into the region**; only restores visibility (unminimize; Windows restores maximized; macOS exits native fullscreen) | No (but exits the target's existing native fullscreen) | **Moves to the target's title bar** |
| Alt+Tab | No | No | Unchanged |

`prefix+g` is for "I'm watching a video on display A; press prefix+g to jump focus to the IDE on display B" — keep the visual layout but switch input focus. The mouse follows to the title bar so apps that need hover (Office toolbars, browser address bar) show their interactive state correctly.

---

## Rejection conditions

`prefix+g` is **stricter** than other region actions — it does not fall back to region 0. With no selected region, no remembered window, or a dead window, it rejects silently before settling the home desktop, so no desktop switch occurs:

| Situation | Behavior |
|---|---|
| No selected_region (including when there is no current scene) | Silently refused (you must have a selection first: `prefix+q N`, or select automatically by left-clicking a layout window / split / replace) |
| The selected `(binding, variant, region)` has no remembered window | Silent |
| The window in that slot is dead | Silent |
| A macOS tile job is running | Silent skip (all region actions are gated) |
| On macOS, the target region's display cannot be settled to its home desktop (missing or disabled "Switch to Desktop N" shortcut, unavailable desktop, or topology mismatch) | Shows the home-desktop failure toast ("Desktop {n} shortcut required" when the shortcut is missing or disabled, otherwise "Cannot return to the target display’s desktop"); aborts focus without restoring, activating, moving the mouse, or recording a recent use |
| Windows fails to read the window rectangle or call `SetCursorPos` | Returns an error (only logged; no UI message); the window has been activated, but subsequent steps (including focus verification and the `prefix+t` recent-use record) are skipped |

> If you want to "focus region 0 no matter what", do it in one chord: `prefix+q` → `0` → `g` (selects region 0 and focuses it immediately).

---

## Interaction with the system focus-stealing protection

On Windows, `activate` first calls `raise_zorder` (TOPMOST → NOTOPMOST to lift the window to the front) and then `SetForegroundWindow`. Under conditions such as shortly after startup, an unresponsive active app, or a UAC prompt, Windows uses the foreground lock to reject that foreground transfer; the window may only flash in the taskbar or be lifted in z-order without receiving keyboard focus. If this happens, click the desktop or the gmux Settings window first to "reset" focus, then press `prefix+g`.

On macOS, activation is app activation + `AXRaise`, and on macOS 14+ (and when the OS version cannot be parsed; skipped on macOS 13) `ensure_focus_after_action` verifies focus: reactivate the app once if needed, set `AXMain`/`AXFocused`, then `AXRaise`; a final mismatch is only logged as a warning (see Trigger flow).
