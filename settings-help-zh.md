---
title: gmux 设置页帮助
---

# gmux 设置页帮助

> **语言** · **中文** · [English](settings-help-en.md) · [日本語](settings-help-ja.md)

本文档从 **设置窗口** 的视角讲清楚 gmux 的核心概念，以及内置快捷键的用法和作用。打开托盘图标 → 「设置」就能看到下面提到的所有页面。

侧边栏从上到下依次是：**显示器 / 显示场景 / 布局 / 应用匹配 / 快捷键 / 系统 / 授权 / 帮助**（「应用匹配」只在 Windows 显示，「授权」只在支持授权激活的构建显示）。这些页面正好对应「先告诉 gmux 我有哪些屏」→「把屏组合成命名场景」→「为场景写布局并绑定快捷键」→「调整触发键」的工作流。

---

## 一、关键概念

gmux 的所有功能都围绕五个概念展开。它们互相依赖，关系如下：

```
显示器（Display）── 注册成 ──▶ 显示场景（Profile）
                                       ▲
                                       │ 引用
                                       │
绑定（Binding）── 包含若干 ──▶ 预案（Variant）
                                       │
                                       └── 引用 ── 布局类别（category）+ 槽位（slot）
                                       └── 引用 ── 应用（app）
```

触发顺序：**按下绑定的快捷键 → 引擎从该 binding 的多个 variant 里挑一个匹配当前显示器的 → 把 variant 里声明的应用放到对应槽位**。

---

### 1. 显示器（Display）

对应设置页：**显示器**。

「显示器」是 gmux 对一块物理屏的命名注册。新装第一次启动时，gmux 会自动探测当前接入的所有屏并注册一份。

每条显示器记录包含：

| 字段 | 含义 |
|---|---|
| `id` | 物理 ID（EDID 序列号 + 型号），同型号多屏靠它区分；`__PRIMARY__` 是「当前主屏」的占位符 |
| `name` | 你给它起的名字（如 `main`、`vertical`、`laptop`），后续在显示场景和预案里都引用这个名字 |
| `orientation` | 朝向：`landscape`（横屏）/ `portrait`（竖屏） |

**为什么注册名而不是直接用物理 ID**：换机或换屏后只要把同名再注册一遍，所有引用都不用动。同一块屏旋转后视为不同记录（横版 + 竖版可以分别注册）。

页面操作：

- **重新探测**：刷新当前接入的物理屏列表；同时短暂在每块屏上画出对应编号便于辨认。
- **隐藏显示器编号**：手动关闭那个编号 OSD。
- **未命名卡片 → 注册**：填一个名字然后保存，那块屏就进入「已注册」区。
- **被某个显示场景引用** 时，该卡片不能直接编辑或删除，需先去显示场景页解绑。

---

### 2. 显示场景（Profile）

对应设置页：**显示场景**。

「显示场景」= 一组已注册显示器的有序集合，代表一种**物理使用环境**。例如：

- `solo` —— 只用主屏
- `home` —— 主屏 + 右侧竖屏
- `office` —— 左屏 + 主屏 + 右侧笔记本

每个绑定的「预案」必须挂在某个场景上。引擎在触发绑定时，按当前**实际接入的屏**挑出匹配的场景对应的预案。

每条场景记录包含：

| 字段 | 含义 |
|---|---|
| `name` | 场景名（如 `home`） |
| `displays` | 屏的有序列表，按拖拽顺序保存；UI 上看到的编号即列表下标 |
| `first_as_default` | 把列表第一块屏当作「默认屏」（要求场景与当前物理屏精确匹配）；用于 prefix+w / prefix+a / prefix+o 面板与静默提示在焦点屏、鼠标屏之后的兜底落屏，prefix+c 的默认目标，以及 `prefix+m N Enter` 的默认交换屏 |
| `quick_swap` | 可选的两块屏对，被 prefix+mm 快捷键专门用于交换 |

页面操作：

- **新建显示场景**：从已注册显示器池子里拖一组进入预览区，按预期摆位调整顺序。
- **拖拽场景卡片排序**：决定显示场景在 OSD 列表里的展示顺序。
- 引擎在加载配置时会比对当前物理屏，匹配上的场景显示为「在线」，否则会有锁标记说明被哪个绑定引用、暂时不可编辑。

---

### 3. 绑定（Binding）

对应设置页：**布局**（左栏一个个条目就是绑定）。

「绑定」= 一个**快捷键** + 描述 + 一组预案。绑定的 key 可以是按键选择器里的任意单键 —— 数字 `0-9`、字母 `a-z`、功能键 `F1`–`F24`、命名键（`Space`、`Enter`、`Tab`、方向键、`Home`/`End` 等）或 OEM 标点（`;` `/` `[` `]` 等），共 85 个。（数字和字母默认展开；功能键、命名键、标点在选择器的折叠分区里。）按 `prefix + <key>` 就触发它（默认 prefix 是 `Ctrl+M`，所以是 `Ctrl+M 1` / `Ctrl+M a` 这种形式）。选择器在 macOS 上仍列出全部 85 个键，但运行时事件 tap 只能把字母、数字、11 个 OEM 标点与 Space/Enter 等映射为 chord；macOS 的配置解析器也不接受方向键、Backspace、F13–F24 等键。

每条绑定包含：

| 字段 | 含义 |
|---|---|
| `id` | 触发键，如 `1` 或 `a` |
| `description` | 绑定描述（左栏显示的标题，如「开发」「会议」「单屏阅读」） |
| `variants` | 一个或多个预案；引擎按当前屏配置挑一个执行 |

页面操作：

- **新建绑定**：填描述 + 选触发键。已被占用的触发键会在选择器里标灰。
- **删除绑定**：连同所有预案一并删除；触发键变为可用。
- **重命名**：右上角 ✎ 图标改 description，触发键不变。
- **左栏排序**：决定绑定在 prefix+w 列表里的基准顺序。最近用过的布局会自动浮到前面（LRU），其余保持这个顺序。

免费版上限是 **9 个绑定**；超过需要升级或试用。

---

### 4. 预案（Variant）

对应设置页：**布局**（右侧详情区里的「预案卡片」）。

「预案」= 同一个绑定在**某个显示场景下**的具体布局描述。一个绑定可以有多个预案，分别绑不同的场景，引擎按当前接入屏自动选。

> 例：绑定「开发」可以挂三套预案 —— 双屏 `home` 用左屏 IDE/右屏文档，三屏 `office` 用左屏 IDE / 中屏 Chrome / 右屏 Slack，单屏 `solo` 用主屏满屏 IDE。出门带笔记本时，只有 `solo` 匹配，按 `Ctrl+M 1` 就走 solo 那套。

每条预案包含：

| 字段 | 含义 |
|---|---|
| `profile` | 预案绑定的显示场景名 |
| `categories` | 给场景里每块屏指定的**布局类别**（横屏 / 竖屏分别有 12 个内置类别 + 通用 `full`） |
| `regions` | 应用与槽位的对应表：哪个 app 放在哪块屏的哪个槽位 |

**布局类别（category）+ 槽位（slot）** 是几何模板：

- 类别决定一块屏被如何切分（如 `quad_h` = 四象限，`halves_h` = 左右两半，`thirds_v` = 竖向三段）。
- 槽位是切分后每块小区域的命名（如 `tl/tr/bl/br`、`left/right`、`top/middle/bottom`）。
- 一块屏选一个类别，类别决定了它有哪些可填的槽位。
- 共 25 个内置类别（横屏 12 + 竖屏 12 + 通用 `full`），无法自定义 —— 保持固定才能让 GUI 编辑器永远「认得」配置。

页面操作：

- **关联显示场景**：在绑定详情区点 +，新建一条预案；选场景 → 给每屏挑类别 → 把应用拖进槽位。
- **编辑**：预案卡片右上角「编辑」图标进入抽屉。
- 当前生效的预案会在卡片上打「当前生效」标识；不匹配当前物理屏的预案会标「不匹配」。
- 应用可以从「已注册」区选，也可以从系统 Start Menu / UWP 列表里挑，第一次选会自动写入应用注册表。

免费版限制：每个预案只能涉及一块屏；多屏预案需要 Premium。

---

### 5. 一句话串起来

> **一台机器接哪些屏 → 注册成「显示器」**。
> **几块屏组成一种使用环境 → 命名为「显示场景」**。
> **想用什么快捷键切一种工作姿势 → 建一个「绑定」**。
> **同一个绑定在不同场景下要做的事不同 → 写多份「预案」**。
> **每份预案描述每块屏切几块、谁在哪块 → 类别 + 槽位 + 应用**。

---

## 二、系统预设快捷键

对应设置页：**快捷键**（页面内依次是「prefix 键」「静默操作提示」「动作快捷键」「高级」；「高级」默认折叠）。

gmux 是一个 **prefix + chord** 系统：先按 prefix 进入「等待第二键」状态，再按一个键触发动作。Prefix 默认 `Ctrl+M`，所有内置动作都需要先按 prefix。

> 「设置 → 快捷键」页面允许修改 prefix、修改每个动作的第二键、清空某个动作的 chord、调整超时与高级选项；下面列出的都是**首次启动的默认值**。改键后即时写入配置并重载，无需重启。

> **每一项都有独立的详细文档**，描述所有可能的用法分支、取消条件和拒绝条件。下表里点动作名即可跳转。

### 2.1 Prefix（前缀键）

| 设置项 | 默认值 | 作用 |
|---|---|---|
| [`prefix`](hotkeys/prefix-zh.md) | `Ctrl+M` | 进入「等待 chord」状态的总开关 |
| 启用 Win 键作为修饰键 | 关 | 仅 Windows 显示；勾上才允许把 Win 当 prefix 的修饰键（macOS 使用 Command / Option / Control / Shift，不显示此项） |
| PREFIX 超时 | 2000 ms | 按下 prefix 后等待第二键的最长时间；设置页下限 500 ms，macOS 运行时上限 10000 ms（Windows 无上限） |

**修改方式**：「快捷键 → prefix 键」点编辑按钮，按下新组合保存。设置页捕获时至少需要一个修饰键：Windows 为 Ctrl / Alt / Shift（勾选后可用 Win），macOS 为 Command / Option / Control / Shift；不允许单独的字母数字。修改即时生效，无需重启。

> 提示：如果托盘图标变红，说明 prefix 没有生效——Windows 常见原因是组合被别的应用抢占；macOS 还可能是缺少辅助功能权限。换一个组合或处理抢占者后到托盘点「重试 prefix」；macOS 授权后也会每 2 秒自动重试。

完整说明：[hotkeys/prefix-zh.md](hotkeys/prefix-zh.md)

### 2.2 触发绑定

按下 prefix 后输入绑定 key 就触发对应布局：

| 按键序列 | 作用 |
|---|---|
| `prefix` `<绑定键>` | 触发 `bindings.<key>`（`0-9`、`a-z`、`F1`–`F24`、命名键或 OEM 标点）—— 引擎按预案声明顺序挑一个匹配当前显示器集合的预案、把窗口摆到位 |

引擎先匹配与当前显示器集合精确一致的预案，再匹配严格子集（忽略多出来的屏）；需要更多屏或不匹配的预案跳过。免费版只考虑第一个单屏显示场景；第 10 个及之后的配置绑定会被锁定（未匹配当前屏的配置绑定同样占编号），快照合成绑定不占免费额度也不会被锁定。

「布局」页左栏的绑定行固定以 `⌃M·<key>` 形式显示触发键（该标签不随自定义 prefix 更新）；「帮助」页则使用当前 prefix。绑定触发的细节（包括 prefix 模式的取消与透传语义）见 [hotkeys/prefix-zh.md](hotkeys/prefix-zh.md)。

### 2.3 布局导航类动作

页面分类：「快捷键 → 动作快捷键 → 布局导航」。

| 动作名 | 默认键 | 完整序列 | 作用 |
|---|---|---|---|
| [`next_layout`](hotkeys/next-layout-zh.md) | `n` | `Ctrl+M n` | 按原始顺序在可用配置布局与内存快照之间向后循环；每前进一步都要重新按完整 `prefix+n` |
| [`prev_layout`](hotkeys/prev-layout-zh.md) | `p` | `Ctrl+M p` | 在同一序列中向前循环；每前进一步都要重新按完整 `prefix+p` |
| [`last_layout`](hotkeys/last-layout-zh.md) | `l` | `Ctrl+M l` | 在最近两个成功记录的配置布局、快照或临时平铺场景之间切换（临时场景可与进入前的场景往返） |
| [`list_layouts`](hotkeys/list-layouts-zh.md) | `w` | `Ctrl+M w` | 列出配置布局与快照；hjkl 选择、Tab 切换最近/原始排序、Space 切换详情、`/` 搜索（支持拼音）、x 删除快照、Enter 确认 |
| [`list_apps`](hotkeys/list-apps-zh.md) | `a` | `Ctrl+M a` | 按应用聚合窗口（OSD）；Enter 平铺该应用的全部窗口；x 关闭窗口、d 最小化窗口（卡片移除、OSD 保持打开）；`/` 搜索 |
| [`tile_recent`](hotkeys/tile-recent-zh.md) | `t` | `Ctrl+M t` | 按最近使用顺序把最近 N 个窗口平铺到各显示器；1 秒内可按数字 1–9（0 = 10）、Enter 用默认值或 Esc 取消 |
| [`save_layout`](hotkeys/save-layout-zh.md) | `s` | `Ctrl+M s` | 把当前窗口布局保存为内存快照（重启丢失），加入 `prefix+n/p/l` 与 `prefix+w` 导航；空采集不建快照但会消耗一个序号 |

补充要点：

- `list_layouts` 与 `list_apps` 共用 `layout_list_timeout_ms`（默认 30000 ms）作为 OSD 最长显示时间；两者都支持 hjkl 导航和超时关闭，鼠标点击语义见各自详细文档。
- `list_apps` 在 macOS 需要辅助功能权限；收集窗口前会无条件把各显示器切回各自的主桌面（切回失败时显示主桌面失败提示并不打开 OSD）。
- `tile_recent` 的默认数量由 `[engine] recent_tile_count` 控制：`"auto"`（默认）在 1/2/3 块屏时取 3/4/5 个，4 块取 5 个，5 块及以上等于显示器数量；也可设为 1–10 的固定值。平铺结果会形成临时布局。

### 2.4 区域操作类动作

页面分类：「快捷键 → 动作快捷键 → 区域操作」。

「区域（region）」= 当前预案的某一块屏 × 某一个槽位。例如四象限的左上、左右两半的左半。除了 `prefix+q` 输入编号（逐位预览、Enter 或超时提交，≥10 时可用第二位 `q` 进入多位输入），也可以直接左键点击当前布局里的窗口来选中它所在的区域（不弹 OSD）。

选区并非所有动作的硬性前提：`prefix+g` 必须有选中区域且有窗口；`prefix+f / z / x / d` 在无选中时默认作用于 region 0；`prefix+c` 在无选中时使用默认拆分目标（默认屏上面积最大的可见区）。

| 动作名 | 默认键 | 完整序列 | 作用 |
|---|---|---|---|
| [`show_regions`](hotkeys/show-regions-zh.md) | `q` | `Ctrl+M q <digit>`、`Ctrl+M q q <digits> Enter`，或 `Ctrl+M q <动作键> <digit>` | 画面上画出所有 region 编号；按数字预览/提交选区，`q` 进入多位模式，动作键可终止输入并立即对该区执行对应区域动作 |
| [`cycle_region`](hotkeys/cycle-region-zh.md) | `f` | `Ctrl+M f` | 在已选 region（或 region 0）里选择当前 app 的窗口：默认弹出缩略图网格（`cycle_region_mode = grid`），hjkl 选择、Enter 摆放；可切回顺序轮换（`sequential`），顺序模式会话时间窗 `cycle_timeout_ms` 默认 3000 ms |
| [`fullscreen`](hotkeys/fullscreen-zh.md) | `z` | `Ctrl+M z` | 已选 region 临时全屏；再按一次还原（同一绑定+预案内同屏单全屏） |
| [`focus_region`](hotkeys/focus-region-zh.md) | `g` | `Ctrl+M g` | 把已选 region 的窗口恢复（取消最小化/还原最大化/退出原生全屏）、激活并把鼠标移到标题栏；不把窗口摆到 region 矩形；成功后同时计入 `prefix+t` 的最近窗口 |
| [`split_region`](hotkeys/split-region-zh.md) | `c` | `Ctrl+M c` 然后弹应用选择器 | 在已选 region（或默认目标）内切分或替换应用；默认模式由 `split_default_mode` 决定（默认 split，选择时按 Tab 临时切换）；区域太小无法切分时强制 replace |
| [`open_window`](hotkeys/open-window-zh.md) | `o` | `Ctrl+M o` 然后弹应用选择器 | 在当前屏/指定屏选应用，把窗口临时放到相邻屏（不占 region 槽位）；默认大小为落点屏工作区的 75%（`open_window_percent`，50–100），窗口进入 `prefix+o` 临时打开层 |
| [`close_window`](hotkeys/close-window-zh.md) | `x` | `Ctrl+M x` | 关闭已选 region（或 region 0）的当前窗口；Windows 发 `WM_CLOSE`，macOS 走 AX 关闭按钮；`prefix+o` 临时打开层存在时优先处理栈顶 |
| [`collapse_region`](hotkeys/collapse-region-zh.md) | `d` | `Ctrl+M d` | 回收已选 region（或 region 0）并最小化窗口（Windows `SW_MINIMIZE`，macOS `AXMinimized`）——不关闭；region 占用立即回收，split 子区会合并，窗口可从任务栏/Dock 还原但布局占用不会自动恢复 |

补充要点：

- 快照场景有 live layout（现场）时，`show_regions`、`fullscreen`、`focus_region`、`split_region`、`close_window`、`collapse_region`、`swap_regions` 和普通布局一样可用（调整留在内存现场，`prefix+r` 按快照存档重置）；`cycle_region` 在快照场景有 live layout 时同样可用；`prefix+o` 的临时打开层仍可用 `x` / `d` 处理。
- `cycle_region` 行有「窗口选择模式」下拉（`[hotkey] cycle_region_mode`，默认 `grid`；「网格 (grid)」/「顺序 (sequential)」），`cycle_timeout_ms` 输入框只在顺序模式下显示。两种模式共用同一套候选窗口筛选与 MRU 排序；网格面板的自动关闭时间与 `prefix+w` 共用 `layout_list_timeout_ms`。
- 周期回收由 `region_cleanup_interval_ms`（默认 1000 ms）驱动：窗口已关闭的 region 总是回收；split 子区窗口最小化且同根子树仍有正常窗口时合并回收；单独顶层的整屏最小化不会触发回收。

### 2.5 显示器与其他动作

「显示器」分组（页面分类：「快捷键 → 动作快捷键 → 显示器」）：

| 动作名 | 默认键 | 完整序列 | 作用 |
|---|---|---|---|
| [`swap_displays`](hotkeys/swap-displays-zh.md) | `m` | `Ctrl+M m m`、`Ctrl+M m <digit><digit>`、`Ctrl+M m <digit> Enter`、`Ctrl+M m <digit> o`，或 `Ctrl+M m s s`、`Ctrl+M m s <digit> Enter`、`Ctrl+M m s <digit><digit>` | 交换两块屏的整套布局：`mm` 快速交换（配置了 `quick_swap` 用它，否则当前物理屏 0/1）、两位数字直接交换、数字+Enter 与默认屏交换、数字+o 设为粘性目标并在该屏打开 `prefix+o` 选择器；`s` 前缀（`s s`、`s 数字 Enter`、`s 数字 数字`）交换两块屏上所有可摆放窗口（不改布局，可见度阈值可在本页设置） |
| [`swap_regions`](hotkeys/swap-regions-zh.md) | `e` | `Ctrl+M e` | 交换当前选中与上一个选中的 region；只有两个 region 时直接交换，空位也交换应用归属；支持配置布局、`prefix+a/t` 临时布局和快照场景（快照交换现场占用者、z 留原 region、不改写快照存档） |

「其他」分组（页面分类：「快捷键 → 动作快捷键 → 其他」）：

| 动作名 | 默认键 | 完整序列 | 作用 |
|---|---|---|---|
| [`show_desktop`](hotkeys/show-desktop-zh.md) | `space` | `Ctrl+M Space` | 系统级显示桌面 / 还原：Windows 走 Shell COM `ToggleDesktop`；macOS 先让所有显示器返回主桌面（失败则中止且不发送 F11），再合成 F11（需要辅助功能权限） |
| [`restore`](hotkeys/restore-zh.md) | `r` | `Ctrl+M r` | 重新执行当前配置布局或快照；清当前场景选区、当前绑定的临时全屏与 live layout（配置布局与快照场景；快照场景重置现场并按存档重新匹配）、全局循环会话；对 `prefix+a` / `prefix+t` 的临时布局跳过 |
| [`open_help`](hotkeys/open-help-zh.md) | `?` | `Ctrl+M ?` | 打开设置窗口的「帮助」页（已打开则聚焦并跳页）；`?` 在引擎里归一化为 `/`，无需按 Shift |

补充要点：

- 设置窗口聚焦时按 `F1` 跳到帮助页；`/about`、`/oss` 两页和 prefix 捕获期间除外。
- `show_desktop` 会先清空 `prefix+o` 临时打开层；`restore` 触发时也会先清空该层，即使随后恢复被跳过或拒绝。
- `swap_displays` 对配置布局、快照和临时布局都可用；快照按新的显示器归属改写存档并作用于现场（现场 split/交换/空槽等调整保留）后重新提交。`s` 前缀是窗口级交换，不依赖当前布局/场景，也不产生快照。

### 2.6 高级设置

「快捷键 → 高级」默认折叠，包含超时、启动并发上限以及以下行为选项（`cycle_region_mode` 下拉和 `cycle_timeout_ms` 输入框位于「区域操作」的 `cycle_region` 行内，一并列在下面）：

| 设置项 | 默认值 | 作用 |
|---|---|---|
| 窗口循环超时（`cycle_timeout_ms`） | 3000 ms | 仅顺序模式：`prefix+f` 在同一区域轮换窗口的会话时间窗（设置页下限 500 ms）；输入框只在窗口选择模式为 `sequential` 时显示在 `cycle_region` 行内；不用于 next/prev |
| LAYOUT LIST OSD 上限（`layout_list_timeout_ms`） | 30000 ms | `prefix+w` 布局列表、`prefix+a` 应用列表与 `prefix+f` 网格选择 OSD 的最长显示时间；设置页下限 2000 ms，运行时下限 500 ms，macOS 上限 10000 ms |
| 命令键后输入超时（`input_timeout_ms`） | 3000 ms | `prefix+q` 选区与 `prefix+m` 交换显示器的按键超时；选区阶段每键重置，交换阶段按下第一位数字后不再重置；下限 500 ms，macOS 上限 10000 ms（Windows 无上限）；旧别名 `region_input_timeout_ms` 仍可读 |
| 区域清理探测间隔（`region_cleanup_interval_ms`） | 1000 ms | 周期探测并回收失效 region 的间隔（窗口关闭总是回收；split 子区最小化且兄弟正常时合并）；设置页下限 200 ms |
| 启动并发上限（`max_parallel_launches`） | 0（自动） | 一次绑定触发时同时冷启动多少个应用；0 = 按 CPU 自动计算，1–32 = 固定值 |
| 窗口选择模式（`cycle_region_mode`） | `grid` | `prefix+f`（含 `prefix+q` 一步到位路径）的窗口选择方式：`grid` 弹出缩略图网格 / `sequential` 每次切换到下一个候选窗口；下拉在「区域操作」的 `cycle_region` 行内；只接受这两个值 |
| 打开大小(落点显示器)（`open_window_percent`） | 75% | `prefix+o` 新窗口占落点显示器工作区的百分比（50–100，100 = 铺满） |
| 应用选择默认模式（`split_default_mode`） | `split` | `prefix+c` 应用选择浮层的默认模式：`split` 切分 / `replace` 原地替换；选择时按 Tab 可临时切换；目标区域太小无法切分时强制 `replace` |

> `picker_timeout_ms`（默认 10000 ms，下限 500 ms，macOS 上限 10000 ms）用于 `prefix+c` / `prefix+o` 应用选择器，只能在配置文件中修改，设置页不提供输入框。

### 2.7 静默操作提示

「快捷键 → 静默操作提示」默认开启：按下热键但前置条件不满足时（如没有可用布局、split 没有可用应用或需要先触发布局、打开窗口时没有可用应用、`prefix+m` 交换前置条件不满足等），会在锚定显示器（焦点窗口所在屏 → 鼠标所在屏 → 配置默认屏）的工作区中央弹一行短提示，避免「以为没反应其实是被静默丢弃」。同一条提示 3 秒内只弹一次；关闭后这些静默路径只写日志。

并非所有失败都受这个开关控制：辅助功能权限撤销、macOS 显示桌面不可用、切回主桌面失败/缺少快捷键、临时窗口已变化、快照保存/空采集/无可恢复窗口等提示仍会直接显示。小区域执行 `prefix+c` 不再提示「区域太小」，而是锁定为 `replace` 模式继续打开选择器。

### 2.8 一键恢复默认

「快捷键」页右上的「恢复默认」按钮会把 prefix、5 个超时字段（`timeout_ms`、`cycle_timeout_ms`、`layout_list_timeout_ms`、`input_timeout_ms`、`region_cleanup_interval_ms`）以及全部 20 个动作 chord 重置回首次启动的默认值（会移除已废弃的 `region_input_timeout_ms`）。静默提示开关、`cycle_region_mode`、`open_window_percent`、`split_default_mode`、`picker_timeout_ms` 等其它设置保持不变。如果默认值会和你已有的某条绑定撞键，恢复会被拒绝并列出冲突，让你先手动改键。

---

## 三、其它设置页简述

| 侧边栏入口 | 主要作用 |
|---|---|
| **应用匹配**（Windows 侧栏显示） | 查看每个已注册应用的启动方式与窗口匹配信号；窗口形态变后可重新匹配 |
| **系统 → 语言** | 切换界面语言（跟随系统 / 中文 / English / 日本語） |
| **系统 → 引擎** | 开关「窗口不足时自动启动新实例」，调整快照窗口可见度阈值、最近窗口平铺数量 |
| **系统 → 日志** | 设置日志级别、目录、轮转策略，导出诊断包 |
| **授权**（支持授权激活的构建显示，例如 macOS） | 查看授权/试用状态并激活或续期 |
| **帮助** | 速查当前 prefix、所有绑定的触发键、所有已启用动作 chord（按动作分组、点击可打开对应文档）—— 改完快捷键随时回来确认 |

---

## 四、配置文件位置

所有 GUI 改动最终落到一份 TOML：

```
%APPDATA%\gmux\config.toml
```

直接编辑这份文件并触发 **托盘 → 重新加载配置** 也能生效；GUI 是「另一种入口」，不是必经路径。配置可以丢进 git / Dropbox 同步，但 `display_profiles` 里的 EDID 序列号是**特定机器的**，跨机器需要重新探测显示器或预先给两台机器对应的屏取一致的 `name`。