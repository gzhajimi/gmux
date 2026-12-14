---
title: prefix+space — 显示桌面
---

# prefix+space — 显示桌面 / 还原

> **语言** · **中文** · [English](show-desktop-en.md) · [日本語](show-desktop-ja.md)

[← 返回设置页帮助](../settings-help-zh.md)

`prefix+space` 切换系统桌面显示状态：露出桌面 ↔ 恢复窗口。

> 默认 chord：`space` · 配置项：`show_desktop` · 在「设置 → 快捷键 → 其他」改（配置文件里是 `[actions] show_desktop`；清空即可禁用）

---

## 行为

- **Windows**：通过 Shell COM 的 `IShellDispatch4::ToggleDesktop` 切换桌面（等价于系统 `Win+D`）：第一次最小化所有窗口露出桌面，再按一次还原。
- **macOS**：发送一次合成的 F11 按键（key code 103，macOS 默认的「显示桌面」功能键）触发系统切换；需要辅助功能（Accessibility）权限。若在系统设置里改过「显示桌面」快捷键，实际效果跟随系统对 F11 的绑定。

等价于系统的显示桌面，只是改走 prefix —— 适合不想给系统单独留快捷键的用户。

---

## 触发流程

直接按 `prefix+space`，无需第二键。触发时会先清空 `prefix+o` 建立的临时打开栈（之后 `prefix+d` / `prefix+x` 不再作用于那个临时窗口）。

---

## 注意

- 这是一个**系统级**的桌面切换，不区分 gmux 摆放的窗口和别的窗口 —— 作用于系统桌面上所有普通应用窗口。
- 还原时也是由系统统一恢复。如果你在桌面隐藏期间又手动操作了某些窗口，再按 `prefix+space` 的结果由系统决定，gmux 不做特殊处理。
- 不影响 selected_region / 当前布局 / 全屏标记，也不会等待或取消正在进行的窗口摆放回合（macOS 上进行中的回合会继续跑完；Windows 没有后台摆放线程）。
- 只能通过 prefix chord 触发，不能通过 `prefix+q` 区域命令触发。

---

## 拒绝条件

| 情况 | 行为 |
|---|---|
| 平台 | Windows / macOS 都会尝试执行；不依赖 layout / selected_region 等 gmux 状态（快照场景或平铺进行中也不拦截） |
| Windows COM 调用失败 | 动作返回 Err，只写日志，无 toast / OSD 提示 |
| macOS 缺少辅助功能权限，或合成 F11 事件创建失败 | 动作返回 Err，只写日志；同时弹 toast：「macOS 暂不支持显示桌面」/ 次要行「将在后续版本提供」（沿用旧版文案，尽管 macOS 已有实现） |
| chord 被清空或改绑 | `prefix+space` 不再触发 `show_desktop`；可在「设置 → 快捷键 → 其他」或 `[actions] show_desktop` 恢复 / 改键 |
