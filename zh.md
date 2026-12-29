---
title: gmux — 场景式窗口管理器 · 窗口管理器的进阶版
---

中文 · [English](index.md) · [日本語](ja.md) · [GitHub](https://github.com/gzhajimi/gmux)

# gmux

**Windows 和 macOS 上的场景式窗口管理器——窗口管理器的进阶版。**
从逐个摆窗口，到按一个键让窗口自动归位、应用自动补位，一键搭好整个场景；已在运行的应用直接复用。

## 工作流程

1. **设置场景** —— 在 gmux 设置界面里点选：显示器、布局、应用、区域。全程图形化，不用手写配置文件。
2. **按 `Ctrl+M` + 一个键** —— 你的 chord（`1`、`2`、`q` …）。
3. **整个场景就位** —— 窗口自动归位，缺失的应用自动补位；已经开着的应用直接**复用**（移动窗口），不关、不重启。

## 获取 gmux

**Windows**：基础功能永久免费 · Premium 试用 30 天。

[**前往 Microsoft Store 获取 →**](https://apps.microsoft.com/detail/9MWP3799MCLH)

**macOS**：基础功能永久免费 · Premium 限时免费领取试用授权。

[**前往官网获取 macOS 版 →**](https://www.ugetai.com)

请在 App 内领取。

**Windows 系统要求：** Windows 10 build 17763 (1809) 及以上，64 位。

**macOS 系统要求：** 请参阅[官网](https://www.ugetai.com)。

## 30 秒看懂

在设置界面里点几下，就配好一个把记事本铺满主屏的 binding：选显示器、挑布局、把应用放进区域。

按 `Ctrl+M` 然后 `1` → 记事本满屏到主屏。再按一次 → 复用同一个窗口（不重启）。

**配置可托管、可同步。** 你在界面里配好的一切，gmux 会存成一份纯文本 TOML。你不用手写它，但它是一份纯文本配置 —— 可以备份、丢进 git / Dropbox / OneDrive 跨机器同步，换机后直接复用：

```toml
[bindings.1]
description = "记事本满屏"
[[bindings.1.variants]]
profile = "solo"
categories = { main = "full" }
regions = [{ on = "main", slot = "maximize", app = "notepad" }]
```

## 为什么是 gmux

**窗口管理器的进阶版。** 普通窗口管理器要你一个一个摆窗口；gmux 按一个键，整个场景一次就位：已开窗口自动归位，缺失应用自动补位，已在运行的应用直接复用、不重启。

- **一键搭好整个场景** —— 从逐个摆窗口，到按一个键让窗口自动归位、应用自动补位。
- **切场景不关应用** —— 已在运行的应用复用现有窗口，缺失的应用自动启动，场景外的窗口保留；关闭窗口是单独的显式动作。
- **多屏自适应** —— 同一场景在不同的显示器组合下自动匹配对应布局。

其他省心的地方：

- **图形化设置** —— 显示器、布局、应用、快捷键都在设置界面里点选，不用手写配置文件。
- **Prefix 键** —— `Ctrl+M` + 一个键，把全局快捷键空间留给你。
- **配置可带走** —— 配置存为纯文本 TOML，可备份、可跨机同步。
- **无账号、无遥测、无云同步** —— 不需要注册 gmux 账号；Store 购买与试用由 Microsoft 账号处理。

## 免费版 vs Premium

**免费版** —— 永久免费、无广告、无遥测、无账号要求：最多 9 个 binding、1 个 display profile、单显示器 variant。

**Premium**（一次买断、永久授权） —— 无限 binding、无限 profile（家 / 办公室 / 路上）、跨多显示器 variant。

**Windows · 30 天 Premium 试用** —— 第一次触达需要 Premium 的功能时弹对话框，**不需登录账号**，一生一次。

**macOS · Premium 限时免费领取试用授权** —— 请在 App 内领取。

## 文档

- [使用指南](settings-help-zh.md) —— 五个核心概念、所有内置快捷键、设置页逐项说明
- [常见问题](faq-zh.md) —— 热键不响应、多屏识别、跨机同步等
- [隐私政策](privacy-zh.md)

## 反馈

功能建议、bug 报告、配置疑问统一走 [GitHub Issues](https://github.com/gzhajimi/gmux/issues)，方便其他用户搜到同样问题的解答。

---

gmux Windows 版遵循 Microsoft Store 的相应许可条款。macOS 版可从[官网](https://www.ugetai.com)获取。本文档站以 [MIT License](LICENSE) 发布。
