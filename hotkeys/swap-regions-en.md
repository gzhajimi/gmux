---
title: prefix+e — Swap regions
---

# prefix+e — Swap two regions

> [中文](swap-regions-zh.md) · **English** · [日本語](swap-regions-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+e` exchanges the windows and app associations of two regions in the current layout. The default action key is `e`; its config key is `swap_regions`. Change or disable it under Settings → Hotkeys → Region actions.

When the layout has exactly two available regions, they swap directly without a selection. With more than two, select one region and then another; `prefix+e` swaps the current selection with the previous different selection. Select with `prefix+q` or click a window in the layout. Selecting the same region again does not replace the previous selection. Without two valid selections, nothing happens.

You can also select and swap in one chord via `prefix+q`: `prefix+q → N → e` or `prefix+q → e → N` (`e` is the currently bound `swap_regions` key). The target N becomes the current selection and the region selected before the command becomes the previous selection, then N is exchanged with that pre-command selection. If there was no prior selection, layouts with three or more regions only update the current region to N while two-region layouts still swap directly. If N is already the current selection, nothing happens silently; an invalid N (out of range, underlay, missing) is ignored. See [prefix+q](show-regions-en.md).

Empty regions participate. Even if both have no window, their app associations are exchanged. The exchange remains when you switch to another configured layout and return during the same run. Region positions, numbers, and slots stay fixed.

If a region has temporary `prefix+z` fullscreen, the incoming window inherits it; a window moving to a normal region returns to normal. An empty region keeps its fullscreen state for a later occupant.

Temporary layouts created by `prefix+a` and `prefix+t` also support the action. They are discarded as usual when you leave them. Snapshots saved with `prefix+s` are not supported yet.

**macOS home desktop**: before an actual swap, gmux first settles every display back to its own home desktop (already-home displays are skipped; in shared-Spaces mode the whole group switches once). If settling fails (missing or disabled “Switch to Desktop N” shortcut, unavailable desktop, or topology mismatch), it shows the home-desktop failure toast and aborts without swapping. No-op paths (without two valid selections, `q:e:N` where N is already selected, or an invalid N) do not switch desktops.
