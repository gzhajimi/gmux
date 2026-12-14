---
title: prefix+? — Open help
---

# prefix+? — Open Help / cheatsheet

> **Language** · [中文](open-help-zh.md) · **English** · [日本語](open-help-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+?` opens the Settings window at the Help page (cheatsheet); if the Settings window is already open, it is brought to the front and switched to that page.

> Default chord: `?` · Config key: `open_help` · Change in Settings → Hotkeys → Other or `[actions] open_help` in the config file (rebind, clear to disable, or reset to defaults)

---

## Implementation detail of the default key

The config default is `?`; when normalizing, the engine maps `?` to `/` and dispatches on `/` at runtime.

- The prefix phase ignores Shift: pressing the `/` key without Shift fires it, and Shift+`/` produces the same `/` token.
- Windows maps US-layout `VK_OEM_2` to `/`; macOS maps key code `0x2C` (`/`) to `/`.
- The Hotkeys action rows and the Help page display the chord string from the config (default `?`). The chord picker lists canonical punctuation only (it has `/`, not `?`), and both the taken map and conflict checks compare on `/`.
- By default `/` is already taken by `open_help`: in the Settings picker `/` is marked taken and cannot be picked for another action or binding — rebind or clear `open_help` first to reuse `/`.
- In the config file `?` and `/` normalize to the same chord, so they cannot be used as two distinct keys (explicit duplicates are rejected as a conflict).

---

## Behavior

After `prefix+?`:

- Settings window already open → unminimized, shown, focused, and the frontend navigates to `/help`.
- Settings window not open → a new Settings window is created, loads directly onto `/help`, and is brought to the front.
- Firing clears the temporary open stack created by `prefix+o`; it does not change the current layout / selected_region / fullscreen flags and shows no OSD.
- Works from any app and does not depend on layout or window state (available in a snapshot scene or while tiling is in flight).
- Reachable only via its prefix chord; it cannot be triggered through `prefix+q` region commands.

---

## What the Help page shows

The Help page is a dynamically generated cheatsheet:

- **Current prefix**: shows the current prefix (click opens the prefix doc page), with a hint to change it in Settings / Hotkey.
- **All bindings**: chordless placeholder bindings are skipped; each row shows `prefix → <binding key>` plus its description, falling back to `binding <id>` when the description is empty; an empty-state hint appears when there are no visible bindings.
- **Built-in actions**: grouped into Layout navigation / Region operations / Displays / Other (empty groups hidden), listing only enabled (non-empty chord) actions; each row shows `prefix → <chord>` and a description in the current UI language. `show_regions` adds a note listing the current region command keys, and `swap_displays` notes the quick-swap usage; clicking a chord opens that action's doc page (falling back to the bundled offline docs snapshot when online docs cannot be reached).
- **Docs & support**: online docs, report an issue, and About gmux; "About gmux" opens `/about` in the same Settings window (that page has a Back button).

The page loads data on mount and subscribes to `config-reloaded` to refresh automatically; both GUI config saves and "Reload configuration" emit that event. Editing the config file directly does not auto-refresh — reload configuration or re-enter the Help page. Changing the UI language updates the text immediately.

---

## Relationship to F1

When the Settings window is focused, pressing `F1` jumps to the Help page (the frontend calls `router.push("/help")`).

- This is local key handling inside the Settings window and does not go through the engine's `open_help` action / callback, so F1 still works after `open_help` is rebound or cleared (except on the two pages below).
- It only works while the Settings window is focused; it is not a global hotkey, and F1 in another app does nothing.
- While prefix capture is armed (after pressing prefix, waiting for the second key), F1 is forwarded to the engine like any other key and no longer triggers the local Help jump.
- Exceptions: `F1` is ignored on `/about` (About) and `/oss` (Open-source licenses). Both are full-window pages with no sidebar, only a Back / Close button; to reach Help, go back first or use the current `open_help` chord (default `prefix+?`) inside the Settings window. Other pages (including onboarding) do not suppress F1.

---

## Rejection conditions

| Situation | Behavior |
|---|---|
| Standalone CLI / test build (e.g. `gmux-dev`) without an installed `open_help` callback | The engine writes a debug log only; silent no-op |
| Very early during Tauri startup, before the help callback is installed | The outer callback exists but its slot is empty; silent no-op |
| Settings window creation fails (abnormal) | The `build()` error is ignored; silent no-op |
| `open_help` chord cleared or rebound | `prefix+?` no longer fires `open_help`; edit in Settings → Hotkeys → Other or `[actions] open_help` |
| Normal Tauri run with the chord matched | Same on Windows and macOS, independent of layout / region gmux state: focuses the existing Settings window and navigates to `/help`, or creates one that lands on `/help` |

F1 rejection cases are covered in "Relationship to F1" above (`/about`, `/oss`, unfocused window, or prefix capture active).
