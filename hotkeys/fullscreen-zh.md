---
title: prefix+z — 区域临时全屏
---

# prefix+z — 选中区域临时全屏

> **语言** · **中文** · [English](fullscreen-en.md) · [日本語](fullscreen-ja.md)

[← 返回设置页帮助](../settings-help-zh.md)

`prefix+z` 把选中 region 的当前窗口放大到**整块显示器的工作区**（避开任务栏 / Dock），再按一次退出临时全屏。普通 region 会回到原矩形；标记为 `is_native_maximize` 的 region 会回到最大化状态。

> **快照场景**：快照场景有 live layout（现场）时，`prefix+z` 与普通布局一样可用；全屏标记和普通布局同一套，键为 `(binding, variant, region)`（快照场景即 `(#sN, #sN, region)`）。退出全屏时同屏场景窗口按 region z 序列恢复置前（窗口回到所在 region 的 z 层，重叠的邻居可能盖住它；焦点给恢复后的最前 z 窗口）；切走再切回标记保留；`prefix+r` 在快照场景会清掉当前绑定的全屏标记；删除快照会清标记。快照场景没有 live layout 时（例如重置后尚未重建）不生效、只写日志。详见[保存快照](save-layout-zh.md)。

> 默认 chord：`z` · 配置项：`fullscreen` · 在「设置 → 快捷键 → 区域操作」改

---

## 触发流程

```
1. （可选）按  prefix+q N    选中 region；不选默认 region 0
2.        按  prefix+z       目标窗口放大到整屏工作区
3.        再按  prefix+z      退出临时全屏并恢复摆放
```

> 一步到位：`prefix+q` → `z` → `数字`，选中该区并立即执行本操作（详见 [prefix+q](show-regions-zh.md)）。
>
> 临时平铺场景（`prefix+a` / `prefix+u` / `prefix+t` 打开）里同样生效；离开临时场景时，临时场景里带全屏标记的窗口会恢复到原 leaf 矩形（标记保留），用 `prefix+l` 返回时重新全屏。

macOS 上，在确定目标 region 及目标窗口有效之后、执行全屏切换之前，会先把目标 region 所在显示器切回主桌面（已位于主桌面则跳过；共享 Space 模式只切一次）。切回失败时显示主桌面失败提示并中止，不改变全屏状态。没有当前场景、目标 region 无效或目标窗口已死时会在切回桌面之前静默跳过，不会切换桌面。

---

## 为什么叫「临时全屏」

它**不修改预案**：

- 状态只存在引擎运行时的全屏标记里，键为 `(binding, variant, region)`；不写 TOML，也不修改 variant 定义。
- 切到别的绑定再切回：只要回到同一个 `(binding, variant, region)`，标记保留，重新摆放时仍按整屏工作区处理；variant 或 region 变化后，旧标记不再匹配当前场景、不会生效；失效 region 清理会删掉当前 variant 下被移除 region 的对应标记。
- `prefix+r`（restore）只清掉**当前绑定**的所有 region 全屏标记，再重新应用当前布局（普通布局按 TOML 重摆；快照场景清掉现场并按快照存档重新匹配摆放）；其它绑定的标记不动。临时场景的 restore 本身被跳过。
- 关闭 region 当前窗口（`prefix+x`）、回收 region（`prefix+d`）、失效 region 清理、删除快照、配置重载、许可证 tier 变化触发的重编译、显示器拓扑重新检测，会清掉对应或全部全屏标记；替换 region 窗口（replace）会保留该 region 的全屏标记；提交/切换快照不会清掉已有标记。
- 在临时平铺场景中按 `prefix+z` 使用临时场景自己的 `(binding, "temp", region)` 标记；离开临时场景只是挂起保留（标记、选区、槽位等现场都保留），先把带标记的窗口物理放回原 leaf 矩形（600 ms 校验，未落定只记日志）；之后用 `prefix+l` 返回临时场景时，这些窗口会重新全屏。只有临时场景被清理（被挤出历史槽位或遇到重置）时才丢弃它的标记、选区和槽位。
- 快照场景里 region 可以重叠，z 序是 region 的属性（0 最前，初始 z = 快照条目序号）：进入全屏时目标作为临时 cover 置顶（不改 z）；退出全屏时同屏场景窗口按 region z 序列恢复置前，目标回到所在 region 的 z 层（重叠的邻居可能盖住它），焦点给恢复后的最前 z 窗口而不是目标窗口。配置布局与临时场景退出全屏同样按 region z 序列恢复（配置布局按 region 编号 z；临时场景的 z 在平铺安装时按铺排顺序记录）。split 子块继承父 region 的 z，交换 region 只换占用者、z 留原 region。

---

## 同屏单全屏规则

在同一绑定、同一 variant 下，引擎通过 `prefix+z` 提升一个新的全屏 region 时，会先降级同一块屏上其它已全屏的 region：

> 如果你在屏 A 的 region 1 已经全屏，用一步到位 `prefix+q` → `2` → `z` 把屏 A 的 region 2 升为全屏：
> - 引擎先清掉 region 1 的全屏标记，并把它恢复到 region 矩形（`is_native_maximize` 的 region 走 `place_maximized`，否则用 600 ms 校验的 `place_window_verified` 放回原矩形）。
> - 然后把 region 2 设为全屏并 `place_maximized`。

降级只针对当前 live 布局里仍可见、同屏、同绑定同 variant 且带全屏标记的其它 region。若目标 region 不在可见 leaf 中（例如解析回退到编译 region），降级会跳过，但目标仍会被标记为全屏并最大化。其它 region 的窗口缺失或已死时只清标记、不做几何恢复；降级或还原的几何写入未落定时只记录警告日志，不弹提示。

跨屏不互相影响：屏 A 的 region 1 全屏 + 屏 B 的 region 3 全屏可以同时存在。其它绑定或其它 variant 的标记也不受影响。

---

## 与 cycle_region (`prefix+f`) 的配合

如果选中 region 当前处于全屏（该 `(binding, variant, region)` 有全屏标记）：

- `prefix+f` 轮换出来的下一个窗口**继承全屏标记**，按整屏工作区摆放，摆放成功后写入该 region 的 slot，标记保持：
  - Windows：用 `restore_if_needed` + `move_window` 摆到 `display.work_area`（普通窗口状态填满工作区，不调用 `SW_MAXIMIZE`）。
  - macOS：走最大化计划，最终 `place_maximized` 移到该显示器可见工作区，不进入系统原生全屏。
- 这样可以「全屏轮播」同 app 的多窗口。
- 如果该 region 没有全屏标记，循环摆放的原生最大化规则按 [cycle_region](cycle-region-zh.md) 页所述处理。

---

## 与 close_window (`prefix+x`) 的配合

`prefix+x` 关掉 region 的当前窗口，或 `prefix+d` 回收该 region 时，都会同时清掉该 region 的全屏标记。下次给该 region 摆新窗口时不会被旧标记影响。

---

## 拒绝条件

以下情况都在切回主桌面之前被拒绝，因此不会切换桌面：

| 情况 | 行为 |
|---|---|
| 当前是快照场景且没有 live layout（例如重置后尚未重建） | 静默（只写日志） |
| macOS 有 tile 任务在运行 | 静默跳过（所有区域操作都被门控） |
| 当前没有可用布局 / 无法确定当前场景的 variant | 静默 |
| 目标 region（有选区时为选区，否则为 region 0）在当前场景找不到对应 region | 静默；同时清掉该 `(binding, variant, target)` 的过期全屏标记 |
| 目标 region 的槽位没有窗口 | 静默；同时清掉该过期全屏标记 |
| 目标窗口已死 | 静默；同时清掉该过期全屏标记 |
| macOS 无法把目标 region 所在显示器切回主桌面（缺少或禁用了「切换到桌面 N」快捷键、桌面不可用或拓扑不匹配） | 显示主桌面失败提示（缺少或禁用快捷键时 `需要「切换到桌面 {n}」快捷键`，否则「无法返回目标屏桌面」）；中止本次全屏操作 |

---

## 不是真正的全屏 API

这里的「全屏」在两端都是把窗口占满显示器的可见工作区（避开任务栏 / Dock），**不是**系统独占全屏或原生全屏（不会创建或进入原生全屏 Space）；但 macOS 上执行前会先把目标显示器切回主桌面：

- Windows：进入走 `place_maximized`（窗口在别的显示器时先还原并用 `SetWindowPos` 搬到目标屏工作区，然后激活并 `maximize_native` → `ShowWindow(SW_MAXIMIZE)`）。这是普通的最大化窗口状态，不是 Win+Shift+Enter 那种独占全屏，不会触发显示器模式切换，也不会让游戏走全屏渲染路径。
- macOS：进入走 `place_maximized`，用 AX 把窗口几何改为目标显示器的可见工作区（`visibleFrame`），不会调用 AppKit 原生全屏切换，也不会创建或进入原生全屏 Space；但执行全屏切换前会先把目标 region 所在显示器切回主桌面（失败则提示并中止）。
- 退出时：普通 region 用 `place_window_verified` 放回原 region 矩形（600 ms 校验预算；macOS 校验未落定只记录警告日志）；`is_native_maximize` 的 region 走 `place_maximized`（Windows 仍是 `SW_MAXIMIZE`，macOS 仍是可见工作区）。恢复几何后，同屏场景窗口按 region z 序列重新置前，焦点给恢复后的最前 z 窗口（配置布局按 region 编号 z；临时场景按平铺安装时记录的铺排顺序 z）。
