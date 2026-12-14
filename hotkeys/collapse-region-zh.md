---
title: prefix+d — 回收区域（最小化窗口）
---

# prefix+d — 回收选中区域并最小化其窗口

> **语言** · **中文** · [English](collapse-region-en.md) · [日本語](collapse-region-ja.md)

[← 返回设置页帮助](../settings-help-zh.md)

`prefix+d` 把选中 region 的当前窗口**最小化**，并立即回收它在布局中的占用。和 [`prefix+x`](close-window-zh.md) 不同，它**不关闭**窗口——应用继续运行，窗口随时可以找回。若 `prefix+o` 的临时打开层非空，则优先处理栈顶条目：条目有效时最小化那个窗口，不触碰选中 region（见 [prefix+o — 打开窗口](open-window-zh.md)）。

> **快照场景**：快照没有可操作的 region，区域动作整体不生效；但临时打开层在快照判断之前处理，所以 `prefix+o` 打开的窗口仍可用 `prefix+d` / `prefix+x` 收起/关闭（见 [prefix+o — 打开窗口](open-window-zh.md)）。由 `prefix+a` / `prefix+t` 平铺生成的临时布局是真实 live layout，不属于快照，区域动作照常可用。若当前是快照，请先用 `prefix+n/p/l` 或 `prefix+w` 切到配置布局。详见[保存快照](save-layout-zh.md)。

> 默认 chord：`d` · 配置项：`collapse_region` · 在「设置 → 快捷键 → 区域操作」改

---

## 为什么需要这个键

`prefix+d` 是为「临时切窗、用完回收」这条工作流专门设计的：

1. 布局已经摆好，你临时想塞一个 app 看一眼——用 [`prefix+c`](split-region-zh.md) 把某个 region 切一刀，在腾出的子区里放它，不打乱其他已摆好的 app。
2. 看完要收掉这个临时窗口、把切出来的子区还回去，**但不想动那个 app**（它可能是浏览器、终端，后面还要用）。
3. 这时按 `prefix+x` 不合适——`x` 是 [`close_window`](close-window-zh.md)，会**真的关掉**窗口，可能弹「保存？」、甚至丢数据。
4. 用 `prefix+d`：只把窗口**最小化**（应用还活着），同时把切出来的子区合并回兄弟区，布局恢复到切之前。窗口之后可从任务栏 / Dock 还原——临时用完即收，零误伤。

> 一句话：`prefix+c` 开临时窗，`prefix+d` 收临时窗；要真关窗才用 `prefix+x`。

---

## 触发流程

```
1. （可选）按  prefix+q N    选中 region；不选默认 region 0
2.        按  prefix+d       临时打开层非空时先处理栈顶；否则最小化该 region 的当前窗口
```

> 一步到位：`prefix+q` → `d` → `数字`，或 `prefix+q` → `数字` → `d`，都会选中该区并立即执行本操作（详见 [prefix+q](show-regions-zh.md)）。

---

## 最小化语义

`prefix+d` 先处理临时打开层；没有待处理条目时，才最小化选中 region 的当前窗口。

**临时打开层优先（LIFO）**

- 只要临时打开层非空，`prefix+d` 只处理栈顶条目并消耗本次按键，不再进入 region 路径。
- 栈顶窗口仍存在、未最小化，且当前外框与记录位置每轴相差不超过 8 px：按平台最小化该窗口并弹出条目；不回收 region，也不改变布局槽位或全屏状态。
- 栈顶窗口已最小化、外框无法读取或与记录不一致：弹出「临时窗口已发生变化」提示，并把条目移出临时层。
- 栈顶窗口已不存在：静默弹出条目，不弹提示。
- macOS 辅助功能权限不可用或处理中丢失：弹出「辅助功能权限已撤销」提示，保留该条目。
- 失效或已消失的条目不会回退去最小化 region 窗口。临时打开层先于快照判断和 macOS tile-job 检查，因此快照场景或平铺任务进行中仍会先处理栈顶。
- 除 `prefix+o` / `prefix+d` / `prefix+x` 外，其它快捷键或布局绑定会清空整个临时打开层；再次 `prefix+o` 继续入栈（详见 [prefix+o — 打开窗口](open-window-zh.md)）。

选中 region 的窗口：

- **Windows**：调用 `ShowWindow(SW_MINIMIZE)`；窗口缩到任务栏，应用继续运行。
- **macOS**：对解析到的窗口设置 `AXMinimized = true`。需要辅助功能权限；无法解析窗口时不会最小化。没有关闭流程式的保存确认。
- **不可拦截、不会触发保存**：没有「保存？」握手，不会因未保存数据被拒绝。
- **布局照常回收**：无论平台请求是否成功，引擎都会立即回收目标 region 的占用（见下）；若请求失败，窗口可能仍停在原位，但区域占用已经移除。
- **随时找回**：点任务栏 / Dock 还原窗口，或重新触发 binding（见下）。

---

## 回收后会发生什么

- 清除目标 region 的临时全屏标记。
- **立即回收目标占用**；布局树的变化与 `prefix+x` 相同：
  - 目标是 split 出来的子区：该子区被移除，兄弟内容提升并扩张到父区域位置，存活的兄弟窗口会被移动到新的矩形，空间归还给兄弟；相关旧 region id 失效。
  - 目标是顶层（未 split）的 region：节点不删除，只清空窗口，保留编号、位置、显示器和槽位名——region 仍在，但成为空位。
  - 若一次清理把整个 split 子树清空，根节点会收拢为一个空 region；顶层 region 始终保留。
- **相关状态清理**：忘记指向失效/回收 region 的选中状态，清掉对应全屏标记和该 binding 跨 variant 的槽位记忆，清掉当前场景的绑定窗口分配，并清除 cycle 会话。
- 引擎**不会**自动给空出来的 region 摆下一个窗口。
- 想把窗口找回来：
  - 窗口从未销毁：在任务栏 / Dock 点一下即可还原。
  - 重新触发同一个 binding 会复用当前 live layout：仍保留的顶层空位可按 binding 的正常窗口发现（包括最小化窗口）重新还原并摆放；已被移除的 split 子区不会被同一个 binding 重建。
  - `prefix+r` 会重置当前 live layout 并重新应用当前 binding（临时平铺场景下会被跳过）；不在 binding 中的临时 split 窗口不会因此重建。
  - 选中 region 后，`prefix+f` 用于轮换该应用的其他窗口。

**周期回收（含手动最小化）**：引擎还会周期性检查当前布局的叶子窗口（Windows 用定时器，macOS 用后台探测线程；间隔由 `[hotkey].region_cleanup_interval_ms` 控制，默认 1000 ms）。每个带窗口的叶子按状态分类：

- **Dead**：总是回收。
- **Minimized**：仅当同一根子树（共享同一个顶层 region 的 split 区域树）中仍有 **Normal** 叶子时回收，由正常窗口吸收空间；整棵根子树都最小化（例如 Win+D 全部最小化）则保持不动。
- **Normal / Hidden**：不回收；Hidden（macOS 探测缺失或过时的结果按 Hidden 处理）也不吸收空间。

macOS 辅助功能权限不可用、扫描中权限丢失、布局已变化或布局 worker 正忙时会跳过该次探测。单独的顶层 region 被最小化时没有同根 Normal 叶子可吸收空间，因此不会被周期回收；手动最小化 split 子区窗口时，只要兄弟仍正常显示，该子区也会被周期回收并合并。

---

## 与 prefix+x（关闭）的区别

`prefix+d` 和 [`prefix+x`](close-window-zh.md) 在布局侧做同一件事：立即清除目标全屏标记并回收目标占用——split 子区被移除、兄弟扩张，顶层 region 保留为空位。区别在于对**窗口**做了什么：

| | `prefix+d` collapse_region | `prefix+x` close_window |
|---|---|---|
| Windows 动作 | `ShowWindow(SW_MINIMIZE)` | `PostMessageW(WM_CLOSE)` |
| macOS 动作 | 设置 `AXMinimized = true` | 按 `AXCloseButton`，回退 `AXCloseAction` |
| 窗口去向 | 最小化，仍存活 | 关闭（应用自己决定） |
| 「保存？」对话框 / 应用可拦截 | 否 | 是（可能弹出保存面板） |
| 丢数据风险 | 无 | 可能（未保存文档） |
| 可逆 | 窗口可还原；布局占用不自动恢复 | 无撤销；布局占用不自动恢复 |
| 回收目标占用 | 是（立即） | 是（立即） |
| 回收 split 子区（兄弟扩张） | 是 | 是 |

> 经验法则：想「先收起来、回头还要」用 `prefix+d`；想真的「关掉」用 `prefix+x`。

---

## 拒绝条件

以下均指临时打开层为空时的 region 路径；临时打开层非空时只按上文处理栈顶，不会落到 region。

| 情况 | 行为 |
|---|---|
| 当前没有可用布局 | 静默（只记日志） |
| 当前场景没有可用 variant | 静默；不清全屏标记 |
| 当前是快照场景 | 不执行区域动作 |
| selected_region 对应位置没有可用 region、槽位没有窗口，或窗口已不存在 | 静默；同时清掉该目标 region 的 stale 全屏标记 |
| macOS 平铺任务（tile job）尚未完成 | 跳过本次操作（只记日志） |
| macOS 停止布局 worker 超时（quiesce 超时） | 跳过本次收起 |

---

## 收错了 region 怎么办

什么都没被销毁——最小化是非破坏性的。

- 窗口没丢：在任务栏 / Dock 找到它点一下就还原。
- 若它属于当前 binding 的顶层空位，重新触发 binding（或 `prefix+r`）可按正常布局流程重新还原并放回；已被移除的 split 子区不会因再次触发 binding 自动重建。
- 和 [`prefix+x`](close-window-zh.md) 不同，这里没有应用的关闭流程、也没有「保存？」对话框要操心。
