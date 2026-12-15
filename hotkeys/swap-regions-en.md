---
title: prefix+e — Swap regions
---

# prefix+e — Swap two regions

> [中文](swap-regions-zh.md) · **English** · [日本語](swap-regions-ja.md)

[← Back to Settings Help](../settings-help-en.md)

`prefix+e` exchanges the windows and app associations of two regions in the current layout. The default action key is `e`; its config key is `swap_regions`. Change or disable it under Settings → Hotkeys → Region actions.

When the layout has exactly two available regions, they swap directly without a selection. With more than two, select one region and then another; `prefix+e` swaps the current selection with the previous different selection. Select with `prefix+q` or click a window in the layout. Selecting the same region again does not replace the previous selection. Without two valid selections, nothing happens.

Empty regions participate. Even if both have no window, their app associations are exchanged. The exchange remains when you switch to another configured layout and return during the same run. Region positions, numbers, and slots stay fixed.

If a region has temporary `prefix+z` fullscreen, the incoming window inherits it; a window moving to a normal region returns to normal. An empty region keeps its fullscreen state for a later occupant.

Temporary layouts created by `prefix+a` and `prefix+t` also support the action. They are discarded as usual when you leave them. Snapshots saved with `prefix+s` are not supported yet.
