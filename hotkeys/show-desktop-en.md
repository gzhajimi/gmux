---
title: prefix+space — Show desktop
---

# prefix+space — Show desktop / restore

> **Language** · [中文](show-desktop-zh.md) · **English** · [日本語](show-desktop-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+space` toggles the system desktop visibility: show the desktop ↔ restore windows.

> Default chord: `space` · Config key: `show_desktop` · Change in Settings → Hotkeys → Other (or `[actions] show_desktop` in the config file; clear it to disable)

---

## Behavior

- **Windows**: Toggles the desktop through Shell COM `IShellDispatch4::ToggleDesktop` (equivalent to `Win+D`): the first press minimizes all windows to expose the desktop; press again to restore them.
- **macOS**: Posts a synthesized F11 key press (key code 103, the macOS default Show Desktop function key) to toggle the system desktop; requires the Accessibility permission. If you changed the Show Desktop shortcut in System Settings, the effect follows whatever F11 is bound to there.

Equivalent to the system's Show Desktop, just routed through prefix — handy if you don't want to dedicate a separate system shortcut.

---

## Trigger flow

Press `prefix+space` directly; no second key required. Firing clears the temporary open stack built by `prefix+o` (subsequent `prefix+d` / `prefix+x` no longer target that temporary window).

---

## Notes

- This is a **system-level** desktop toggle. It doesn't distinguish gmux-placed windows from anything else — it applies to all normal application windows on the desktop.
- Restore is also handled by the OS as a whole. If you manually moved some windows while the desktop was hidden, pressing `prefix+space` again behaves according to the OS; gmux does nothing special here.
- Does not affect selected_region / the current layout / fullscreen flags, and does not wait for or cancel an in-flight placement round (on macOS the running round keeps going; Windows has no background placement thread).
- Only reachable via its prefix chord; it cannot be triggered through the `prefix+q` region commands.

---

## Rejection conditions

| Situation | Behavior |
|---|---|
| Platform | Attempted on both Windows and macOS; does not depend on gmux state such as layout / selected_region (not blocked in a snapshot scene or while tiling is in flight) |
| Windows COM call fails | The action returns Err; logged only, no toast / OSD feedback |
| macOS lacks Accessibility permission, or F11 event construction fails | The action returns Err and logs; also shows a toast: "Show Desktop is not supported on macOS yet" / "Coming in a later release" (legacy copy, even though macOS now implements it) |
| Chord cleared or rebound | `prefix+space` no longer fires `show_desktop`; edit it in Settings → Hotkeys → Other or `[actions] show_desktop` |
