---
title: prefix+e — 交换 region
---

# prefix+e — 交换两个 region

> **中文** · [English](swap-regions-en.md) · [日本語](swap-regions-ja.md)

[← 返回设置帮助](../settings-help-zh.md)

`prefix+e` 交换当前布局中两个 region 的窗口及其应用归属。默认动作键为 `e`，配置项为 `swap_regions`，可在「设置 → 快捷键 → 区域操作」中改绑或禁用。

当前布局只有两个可用 region 时，直接交换，无需先选区。多于两个时，先选中一个 region，再选中另一个；按 `prefix+e` 交换当前选中和上一个不同的选中 region。可以用 `prefix+q` 选区，也可以点击布局中的窗口。重复选择同一区不会改变上一个选区。没有两个有效选区时，不执行交换。

也可以经 `prefix+q` 一步选中并交换：`prefix+q → N → e` 或 `prefix+q → e → N`（`e` 为当前 `swap_regions` 绑定键）。执行时目标 N 变成当前选区、执行前的选中区变成上一个选区，然后交换 N 与执行前的选中区。执行前没有选中区时，3 个及以上 region 只把当前区更新为 N，2 个 region 仍直接交换。N 本来就是当前选中区时静默无操作；N 不合法（越界、underlay、不存在）时忽略。详见 [prefix+q](show-regions-zh.md)。

空 region 也参与交换。即使两个 region 都没有窗口，它们关联的应用仍会对调；切换到其他配置布局再回来后，交换结果在本次运行中保留。region 的位置、编号和槽位不变。

如果某个 region 正处于 `prefix+z` 临时全屏，交换后进入该位置的窗口继承全屏；移到普通 region 的窗口恢复为普通状态。空位的全屏状态也保留。

`prefix+a` 和 `prefix+t` 产生的临时布局也支持交换，但离开临时布局后该布局会按原有行为丢弃。`prefix+s` 保存的快照暂不支持此动作。
