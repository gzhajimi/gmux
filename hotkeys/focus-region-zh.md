---
title: prefix+g — 聚焦区域
---

# prefix+g — 聚焦选中区域

> **语言** · **中文** · [English](focus-region-en.md) · [日本語](focus-region-ja.md)

[← 返回设置页帮助](../settings-help-zh.md)

`prefix+g` 把焦点跳到选中 region 的当前窗口，同时把鼠标光标移到该窗口的标题栏。它**不**把窗口摆到 region 的目标矩形，但在激活前会先恢复窗口状态：取消最小化；Windows 上最大化的窗口会被还原为普通窗口；macOS 上会退出原生全屏。

> **快照场景**：快照场景有 live layout（现场）时，`prefix+g` 与普通布局一样可用——激活选中现场叶子窗口；选中空槽时静默（没有可聚焦的窗口）。快照场景没有 live layout 时（例如重置后尚未重建）不生效、只写日志。详见[保存快照](save-layout-zh.md)。

> 默认 chord：`g` · 配置项：`focus_region` · 在「设置 → 快捷键 → 区域操作」改

---

## 触发流程

```
1. 先有选区（prefix+q N；没有选区则静默，不用 region 0 兜底）
2. 按  prefix+g          ← 恢复并激活目标窗口，鼠标移到标题栏
```

> 一步到位：`prefix+q` → `g` → `数字`，选中该区并立即执行本操作（详见 [prefix+q](show-regions-zh.md)）。

实际执行顺序：`restore_if_needed`（恢复上述窗口状态）→ `activate`（Windows：临时置顶再取消置顶 + `SetForegroundWindow`；macOS：激活应用 + `AXRaise`）→ 把鼠标移到标题栏 → macOS 14+（以及无法解析系统版本号时；macOS 13 跳过）校验焦点：目标应用不在前台时再激活一次（仍不在前台记警告）；应用当前 AX 聚焦窗口不是目标时，重设 `AXMain`/`AXFocused` 并再 `AXRaise`，最终仍不匹配只记警告日志 → 把窗口记为一次最近使用（更新 `prefix+t` 的最近列表；Windows 会过滤 shell 窗口和系统外壳进程，无法解析的目标跳过）。

macOS 上，在确认选中 region、目标窗口有效之后，在恢复/激活之前会先把目标 region 所在显示器切回主桌面（已位于主桌面则跳过；共享 Space 模式只切一次）。切回失败时显示主桌面失败提示并中止，不恢复、不激活、不移动鼠标、也不记录最近使用。没有选中 region、槽位没有记住的窗口或窗口已死时会在切回桌面之前静默返回，不会切换桌面。

光标位置：Windows 取窗口矩形水平中心、顶边 + `SM_CYCAPTION / 2`，用 `SetCursorPos` 设置；取矩形或设置光标失败时本次动作返回错误，跳过后续步骤（包括焦点校验和最近使用记录）。macOS 取 AX 窗口框水平中心、顶边 + 12 pt，用 `CGWarpMouseCursorPosition`，总是返回成功；解析不到窗口或读不到位置时不移动光标。

临时平铺场景（`prefix+a` / `prefix+t`）里同样可用：先有临时场景里的选区（例如 `prefix+q N` 或左键点击布局窗口）再按 `prefix+g`。

---

## 它和别的「跳焦点」动作的区别

| 动作 | 窗口位置 / 状态 | 全屏 | 鼠标位置 |
|---|---|---|---|
| `prefix+f` | 是（把下一个候选摆进 region） | 继承该 region 的临时全屏 | 不动 |
| `prefix+z` | 是（占满工作区或还原） | 切换临时全屏 | 不动 |
| `prefix+g` | **不摆到 region**；只恢复可见状态（取消最小化；Windows 还原最大化；macOS 退出原生全屏） | 否（但会退出目标已有的原生全屏） | **移到目标标题栏** |
| Alt+Tab | 否 | 否 | 不动 |

`prefix+g` 适合「我在屏 A 看视频，按 prefix+g 把焦点跳到屏 B 的 IDE」这种需要保留布局视觉、只切换输入焦点的场景。鼠标跟到标题栏是为了避免某些应用（Office 工具栏、浏览器地址栏）需要鼠标 hover 才能显示交互态。

---

## 拒绝条件

`prefix+g` 比其它区域操作**更严格**——它不会用 region 0 兜底。没有选中 region、没有记住的窗口或窗口已死时都在切回主桌面之前静默拒绝，不会切换桌面：

| 情况 | 行为 |
|---|---|
| 没有 selected_region（包括当前没有场景） | 静默拒绝（必须先有选区：`prefix+q N`，或左键点击布局窗口 / split / replace 自动选中） |
| selected_region 对应的 `(binding, variant, region)` 没有记住的窗口 | 静默 |
| 槽位里的窗口已死 | 静默 |
| macOS 有 tile 任务在运行 | 静默跳过（所有区域操作都被门控） |
| macOS 无法把目标 region 所在显示器切回主桌面（缺少或禁用了「切换到桌面 N」快捷键、桌面不可用或拓扑不匹配） | 显示主桌面失败提示（缺少或禁用快捷键时 `需要「切换到桌面 {n}」快捷键`，否则「无法返回目标屏桌面」）；中止聚焦，不恢复、不激活、不移动鼠标，也不记录最近使用 |
| Windows 取窗口矩形或 `SetCursorPos` 失败 | 返回错误（只记录日志，不弹提示）；窗口已激活，但后续步骤（包括焦点校验和 `prefix+t` 最近使用记录）被跳过 |

> 如果你想「无论如何都聚焦 region 0」，可以一步到位：`prefix+q` → `0` → `g`（选中 region 0 并立即聚焦）。

---

## 与系统焦点抢夺保护的关系

Windows 的 `activate` 先 `raise_zorder`（TOPMOST → NOTOPMOST 抬到最前）再调用 `SetForegroundWindow`。在启动后短期内、当前应用没响应、UAC 弹窗等情况下，系统会用前台锁拒绝这次前台切换，窗口可能只在任务栏闪烁或只被抬到前层，键盘焦点不转移。如果遇到这种情况，请先点击桌面或当前 gmux 设置窗口让焦点「重置」，再按 `prefix+g`。

macOS 上的激活走应用激活 + `AXRaise`，并在 macOS 14+（无法解析系统版本号时同样；macOS 13 跳过）由 `ensure_focus_after_action` 校验焦点：必要时再激活一次应用、设置 `AXMain`/`AXFocused`，再 `AXRaise`，最终仍不一致只记警告日志（见触发流程）。
