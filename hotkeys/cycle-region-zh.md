---
title: prefix+f — 循环切换区域窗口
---

# prefix+f — 在区域里轮换 app 的多个窗口

> **语言** · **中文** · [English](cycle-region-en.md) · [日本語](cycle-region-ja.md)

[← 返回设置页帮助](../settings-help-zh.md)

`prefix+f` 把选中 region 当前应用的**下一个窗口**拉到这个 region 来。

> **快照场景**：此动作在快照上不生效。快照没有可操作的 region；请先用 `prefix+n/p/l` 或 `prefix+w` 切到配置布局。详见[保存快照](save-layout-zh.md)。

> 默认 chord：`f` · 配置项：`cycle_region` · 在「设置 → 快捷键 → 区域操作」改

---

## 典型场景

布局把 region 0 摆成 Chrome，但你开了 5 个 Chrome 窗口。第一次触发布局把第 1 个 Chrome 摆进 region 0；想看第 2、第 3 个时按 `prefix+f` 一直轮，每按一次切到下一个，循环回到头。

---

## 触发流程

```
1. （可选）按  prefix+q N    选中 region N；不选默认 region 0
2.        按  prefix+f       下一个窗口被移到该 region 并激活
3.        再按  prefix+f      下下一个 …
```

> 一步到位：`prefix+q` → `f` → `数字`，选中该区并立即执行本操作（详见 [prefix+q](show-regions-zh.md)）。

---

## 候选窗口怎么挑

引擎按以下顺序确定候选列表：

1. 先定位目标 region 的 app（优先取 live 布局的可见 leaf，取不到则回退到编译后的 region），并确认目标显示器存在。
2. macOS 会先准备目标显示器的工作区（把显示器切回自己的 home 桌面）；Windows 没有这个步骤。
3. 取该 app 当前可用的窗口：
   - Windows：`find_windows_for_app` 枚举到的窗口。
   - macOS：枚举到的窗口还必须在本轮已回到 home 桌面的显示器上可认领；位于其它 Space 或原生全屏 Space 的窗口不参与循环。
4. 排除其它 region 已占用的窗口（当前绑定已分配的其它 region 窗口；macOS 还会排除 live 布局里其它可见 leaf 的窗口）。
5. 按 MRU 合并排序：MRU 列表里认识的候选按 MRU 顺序排在前面，MRU 不认识的按发现顺序附在后面，重复项去重。
6. 新会话从列表头部开始；如果列表长度大于 1 且头部正好是当前窗口，就跳过头部，从第 2 项开始。
7. 后续按 `f` 在列表里向后走，到末尾回到开头。

> 当前窗口怎么定：Windows 用 slot memory（记住的窗口还在列表里就用它，否则取列表第一项；这个选择会写回 slot memory）；macOS 优先用 slot memory 或 live leaf 记住的窗口，不在列表里时取合并后列表第一项。
>
> 候选数量：Windows 上少于 2 个候选就静默不动。macOS 上唯一例外是列表恰好 1 个候选、当前确实记住了某个窗口，且该候选不同于当前记住的窗口（slot memory / live leaf 记录的那个）——这时仍会把该唯一候选摆进来；否则同样静默。

---

## 循环会话的有效期

按 `f` 的间隔受**循环超时**控制（默认 `cycle_timeout_ms = 3000 ms`）：

- 两次按键间隔**严格小于**超时值（默认 3 秒）才算同一次循环会话，cursor 持续向后走。
- 间隔达到或超过超时值 → 开始新会话，按新会话规则重新选第一个窗口。
- 会话按 `(binding, region)` 绑定，且全局只保存最近一次循环；在别的绑定或 region 上按 `f` 时，进入会话判断后，成功开始/推进会话会替换原会话，候选不足静默返回也会取走原会话，摆放失败则恢复原会话。被替换/取走后回到原绑定不会续上旧 cursor（按当下重新判断新会话）。

平台差异：

- **Windows**：会话期间沿用开始时的候选列表；只有 cursor 指向的窗口已死时才会清掉会话并让本次按键无效。其它候选窗口被关闭不会立刻清会话，直到 cursor 轮到一个已死窗口（清会话且本次无效），或会话过期后重新计算候选。
- **macOS**：每次按键都会重新计算候选，并要求会话里所有窗口仍在当前候选中；都在则继续沿用旧列表推进 cursor（新出现的候选要等新会话才加入），任一旧窗口消失就按新会话处理（改用最新候选，本次仍可能切到新候选）。

切换普通布局或绑定**不会**主动清空会话；但如果切走期间在别的绑定或 region 上成功按 `f` 推进过一次循环，会话已被替换，回来时就是新会话（候选不足的静默尝试也会丢掉原会话；摆放失败会恢复原会话）。会话还会被这些事件清空或失效：

- `prefix+r`（restore）；临时平铺场景下 restore 本身被跳过，但离开临时场景也会清空会话。
- 显示器交换（`prefix+m` 或 profile 的 `quick_swap`）完成（快照场景下若没有窗口可改写、未重新提交，则不会清空会话）。
- 替换 region 窗口（replace）、裁剪/清理导致 region id 失效。
- 切到/提交快照、快照删除、配置重载、许可证 tier 变化触发的重编译、显示器拓扑重新检测。

> 摆放失败时（例如 macOS 拓扑变化、候选正好属于其它 region、或布局写入未落定）：不提交新 slot，cursor 不前进；若之前已有会话会恢复原会话。只有成功摆放（包括 app 限制尺寸后的 Constrained）才更新 slot 并推进会话。

---

## 全屏 / 原生最大化的处理

- 当前 region 带 `prefix+z` 临时全屏标记（按 `(binding, variant, region)` 记录）：轮换新窗口时保留该标记，新窗口按整屏工作区摆放：
  - Windows：走 `restore_if_needed` + `move_window` 摆到 `display.work_area`（普通窗口状态填满工作区，不会调用 `SW_MAXIMIZE`），然后激活。
  - macOS：按全屏覆盖走「先恢复再最大化」计划，最终 `place_maximized` 把窗口移到该显示器的可见工作区，不进入系统原生全屏。
- 没有临时全屏标记时，原生最大化规则按平台区分：
  - Windows：目标 region 的 `is_native_maximize` 为真时走 `place_maximized`（内部 `maximize_native` / `SW_MAXIMIZE`；跨屏时先搬到目标屏工作区再最大化）；否则普通 `move_window`。
  - macOS：不直接采用配置的 `is_native_maximize`，而是看 live 布局中目标显示器是否只有一个可见 leaf 且其宽高都达到工作区的 95% 以上。满足时走最大化计划（`place_maximized`，移到可见工作区）；否则普通移动到 region 矩形。macOS 的循环摆放不会走系统原生全屏链路。
- 摆放结果：Windows 成功与否都返回 Placed 并激活；macOS 先尝试一次摆放（可见窗口为静默写入），若返回 NeedsActivation 会激活后再试一次，仍需要激活则按 `Unreachable` 处理并弹区域警告；恢复失败会发对应区域警告，权限丢失会弹 `ax_permission_lost` toast。摆放失败不提交 slot 和会话。

---

## 选中状态记住

`prefix+f` 以 selected_region 作为目标 region；没有选区时默认 region 0。按 `prefix+q N` 选中后，后续连按 `f / z / g / c / x` 都对 region N 生效，**不需要每次都重新选**。

选区按绑定独立记忆（记录 `(binding, variant, region_id)`）：切到别的绑定后，原绑定的选区只是被隐藏，切回来仍可恢复。选区不只由 `q` 更新：左键点击布局里某个 region 的窗口会静默把选区设为该 region（匹配可见 leaf 的窗口，同窗口取最小 leaf id），split 会选中新窗口所在的子 region，replace 会选中被替换的 region。提交/切换快照不会抹掉原绑定的选区记忆（快照场景读不到它，切回原布局时恢复）；删除快照会清掉该快照 binding 的选区。restore 在普通布局或快照场景会清掉当前场景对应的选区（临时场景下 restore 本身被跳过）；配置重载、tier 重编译、显示器拓扑重检会清空全部选区；失效 region 清理会清掉对应选区；临时场景销毁时清掉临时场景自己的选区。

---

## 拒绝条件

| 情况 | 行为 |
|---|---|
| 当前是快照场景 | 静默（快照没有可操作 region） |
| 当前是临时平铺场景（`prefix+a` / `prefix+t` 打开） | 静默跳过；临时场景不支持 `cycle_region` |
| macOS 有 tile 任务在运行 | 静默跳过（所有区域操作都被门控） |
| 当前没有可用布局 / 当前场景没有编译绑定 | 静默 |
| 目标 region 在 live 布局和编译 region 里都找不到 | 静默 |
| 目标显示器不存在，或 macOS 布局与当前显示器拓扑不一致 | 静默 |
| macOS 目标显示器未能切回 home 桌面（被阻塞） | 弹区域警告 OSD，不循环 |
| region 的 app 不在 `[apps]` | 返回错误；调用方只记录日志，不弹 UI 提示 |
| 没有可认领候选窗口 | 静默 |
| 候选不足（Windows <2；macOS <2 且不满足「唯一候选≠当前记住窗口」） | 静默 |
| cursor 指向的窗口已死 | 清掉会话，本次按键无效 |
| 摆放失败（macOS 拓扑变化、候选属于其它 region、恢复/写入失败） | 不提交、不推进 cursor；保留旧会话；必要时发区域警告 OSD |

---

## 时序参数

| 参数 | 默认 | 设置位置 |
|---|---|---|
| 同会话最长间隔 | `3000 ms` | 快捷键 → 高级 → 窗口循环超时（`cycle_timeout_ms`，界面最小 500 ms） |

超时判定使用严格小于：两次按键间隔必须小于该值才属于同一会话；等于或大于该值即开始新会话。
