---
title: prefix+s — Save the current layout
---

# prefix+s — Save the current window layout as a snapshot

> **Languages** · [中文](save-layout-zh.md) · **English** · [日本語](save-layout-ja.md)

[← Back to settings help](../settings-help-en.md)

`prefix+s` reads the current window arrangement on your displays, saves it as a **layout snapshot**, and appends it to the layout navigation sequence (`prefix+n / p / l` and `prefix+w`). Snapshots live only in memory: quitting gmux discards them and nothing is written to the config file.

A successful save immediately makes the new snapshot the current scene. `prefix+n/p/l` continue from it, and `prefix+r` re-applies it. An empty capture leaves the current scene unchanged.

> Default chord: `s` · Config key: `save_layout` · Change in Settings → Hotkeys → Layout navigation

---

## Which windows are captured

- Ordinary top-level windows: visible, owner-less and not tool windows.
- On macOS, only windows on each display's home Space; minimized windows, native fullscreen windows, apps hidden with `Cmd+H` and windows on other Spaces are excluded. Minimized windows are skipped on Windows too.
- gmux's own windows (including the OSD) are excluded.
- Windows that are mostly hidden behind windows above them (below the visibility threshold; see below) are not saved.

---

## Visibility threshold

- `exposed area = the window's on-screen area − the area covered by windows above it in the stacking order`; the ratio is `exposed area ÷ the window's full area` (including parts past the screen edge).
- Windows below `[engine].snapshot_min_visible_percent` (default 50%) are skipped; set it to `0` to disable the filter.
- Edit it in Settings → System → Engine → Snapshot window visibility threshold, or write the key into `config.toml`.
- Skipped windows still count as occluders for the windows below them; mirrored displays count their shared screen area only once.

---

## What a snapshot stores

- Each window's app, title, window kind (Win32 class name on Windows; AX role / subrole / layer on macOS), position and size relative to its display, and stacking order.
- The window ID is only a matching hint; when a window has been recreated, gmux falls back to matching by app + title + window kind.
- Maximized windows are stored geometrically and restored as ordinary windows of the same position and size; the maximized state is not preserved.
- With nothing to save, gmux shows "No windows to save" and creates no snapshot.

---

## Switching snapshots

- Snapshots appear in the `prefix+w` list under the "Snapshot" profile label and follow configured layouts in creation order for `prefix+n/p`; `prefix+l` toggles between the two most recently visited scenes. They are labelled automatically `.s1`, `.s2`, and so on; since snapshots have no `prefix+<key>` chord, no bracketed key is shown.
- Applying a snapshot only moves windows it can still match; closed windows are skipped and missing apps are **never** launched.
- Positions are reapplied relative to each window's display: on a display of the same size the saved geometry is reproduced exactly, including windows deliberately left hanging past a screen edge. Only when the display resolution changed is the window's origin pulled back inside the display.
- Only the relative stacking order among the snapshot's windows is restored: they are raised back to front and the frontmost one receives focus. Windows outside the snapshot stay where they are.
- After applying a snapshot, `prefix+r` re-applies it. Region-targeted actions (`q` / `z` / `g` / `c` / `x` / `d` / `m` / `f` / `o`) are no-ops on a snapshot scene.

---

## Limits

- Snapshots are not persisted; restarting gmux clears them. Config reloads, license-tier changes and display hot-plugs keep them.
- The Free tier neither locks snapshots nor counts them against the configured binding limit.
- On macOS, gmux first returns the involved displays to their home desktop; if that fails, the snapshot is not applied and a warning is shown.

---

## See also

- [`prefix+w`](list-layouts-en.md): list and switch layouts, including snapshots.
- [`prefix+n / p / l`](next-layout-en.md): navigate across bindings and snapshots.
