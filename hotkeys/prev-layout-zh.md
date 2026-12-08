---
title: prefix+p — 上一个布局
---

# prefix+p — 切到上一个布局

> **语言** · **中文** · [English](prev-layout-en.md) · [日本語](prev-layout-ja.md)

[← 返回设置页帮助](../settings-help-zh.md)

`prefix+p` 是 [`prefix+n`](next-layout-zh.md) 的反向：在匹配的布局列表里向前走一格。

循环包含配置布局和内存快照；配置布局在前，快照按创建顺序在后。当前布局不在列表中时，`prefix+p` 从最后一项开始。

> 默认 chord：`p` · 配置项：`prev_layout` · 在「设置 → 快捷键 → 布局导航」改

---

## 行为

- 列表范围、顺序、跳过规则都和 `prefix+n` 完全一致。
- 头部回到末尾（反向环游）。
- 可以快速连按。
- 静默拒绝条件相同。

---

## 与 next_layout 的关系

`prefix+n` + `prefix+p` 配对用：按 `n` 走过头了，按 `p` 退一格。

如果你只在 2 个布局之间来回切，用 [`prefix+l`](last-layout-zh.md) 比 `n/p` 更顺手 —— 不需要数走了几格。

---

详见 [prefix+n 文档](next-layout-zh.md)。
