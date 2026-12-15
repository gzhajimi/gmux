---
title: prefix 键
---

# prefix 键（默认 Ctrl+M）

> **语言** · **中文** · [English](prefix-en.md) · [日本語](prefix-ja.md)

[← 返回设置页帮助](../settings-help-zh.md)

prefix 是 gmux 一切快捷键的总开关。所有内置动作和绑定触发都先按一次 prefix，再按第二键。

---

## 默认值与修改

- 默认：`Ctrl+M`（配置文件中的 `[hotkey].prefix`）。
- 修改：**设置 → 快捷键 → prefix 键** 点编辑按钮（✎），按下新组合键，再按 `Enter` 或 ✓ 确认；`Esc` 或 ✕ 取消。只按修饰键不会记录。
- 设置页捕获要求至少包含一个修饰键：Windows 为 Ctrl / Alt / Shift，macOS 为 Command / Option / Control / Shift。Windows 默认不接受 Win，需先勾选「启用 Win 键作为修饰键」；该复选框在 macOS 隐藏，macOS 始终接受 Command。
- 直接编辑配置文件时，`[hotkey].prefix` 由各平台的解析器校验，不要求必须带修饰键。配置中的修饰键写法：Windows 支持 Ctrl/Control、Shift、Alt、Win/Super/Cmd/Meta；macOS 支持 Ctrl/Control、Alt/Opt/Option、Shift、Cmd/Command/Win/Super（不支持 Meta）。可用主键因平台而异：
  - Windows：字母、数字、`F1`–`F24`、方向键、常见命名键（`Space`、`Enter`/`Return`、`Esc`/`Escape`、`Tab`、`Backspace`/`Back`、`Delete`/`Del`、`Insert`/`Ins`、`Home`、`End`、`PageUp`/`PgUp`、`PageDown`/`PgDn`）以及 11 个 OEM 标点（`;`、`/`、`` ` ``、`[`、`\`、`]`、`'`、`,`、`.`、`-`、`=`，含各自的 Shift 符号）。
  - macOS：字母、数字、`F1`–`F12`、`Space`、`Enter`/`Return`、`Tab`、`Esc`/`Escape` 以及同样的 11 个 OEM 标点；方向键、`Home`/`End`/`PageUp`/`PageDown`/`Insert`/`Delete`/`Backspace` 和 `F13`–`F24` 不被识别。
- 确认后会写入配置并立即触发引擎重载，无需重启；重载成功会重新注册 prefix，并中止正在进行的 prefix 等待。新组合注册失败时见「prefix 被占用怎么办」。

---

## 工作机制

按下 prefix 后进入**等待 chord 状态**；空闲时引擎不拦截键盘，只在等待期间吞掉作为 chord 或取消信号的按键。

1. 等待期默认 **2000 ms**（在「快捷键 → prefix 键 → PREFIX 超时」修改）。设置页与该写入命令要求下限 **500 ms**，运行时也会把小于 500 ms 的值按 500 ms 处理；Windows 无上限，macOS 夹在 **500–10000 ms**。
2. 等待期间收到的下一键决定后续行为：
   - 某个内置动作的 chord（20 个默认动作：`n/p/l/r/f/q/z/m/e/space/w/g/c/x/d/o/?/a/s/t`；`?` 与 `/` 等价）→ 触发该动作。
   - 某个绑定的 key（可用键见下节）→ 触发该绑定。
   - `Esc` → 静默取消（该键被吞掉）。
   - 超时仍无按键 → 静默取消。
   - 其它键按平台处理：
     - **Windows**：可识别的键（字母数字、`F1`–`F24`、命名键、OEM 标点）会被吞掉并结束等待；若没有对应的动作或绑定，只记日志，不会透传。不可识别的键（如未映射的数字小键盘键）结束等待并**透传**给焦点窗口。`Backspace` 不是取消键，而是普通 chord：结束等待并被吞掉。键盘 hook 只处理 keydown，keyup 始终透传。
     - **macOS**：等待期间事件 tap 吞掉所有非 prefix 的 keydown，不透传。`Esc`、`Tab`、`Backspace` 静默取消；字母、数字、11 个 OEM 标点、`Space`、`Enter` 作为 chord 结束等待；未映射的键（功能键、方向键、`Home`/`End` 等）被吞掉但**不会结束等待**，等待持续到超时或出现下一个已映射键。再次按 prefix 或 prefix 长按自动重复会被吞掉且不会重新计时；其它键的自动重复也不会触发 chord。
   - 等待期间单独按修饰键不会取消等待（Windows 上修饰键直接透传；Ctrl / Shift / Alt / Win / Caps Lock / Num Lock / Scroll Lock 都按修饰键处理）。鼠标点击不会取消 prefix 等待（只有应用/布局选择等面板阶段会被点击取消）。
   - 前台应用切换会取消等待：Windows 忽略 gmux 自己的 OSD 窗口；macOS 忽略 gmux 自身为放置窗口触发的应用激活。

---

## 触发绑定（prefix + 绑定 key）

布局页左栏每个绑定行的触发键固定显示为 `⌃M·1`、`⌃M·a` 这类形式（`⌃M` 是写死的示例，不随当前 prefix 变化）；无 chord 的绑定显示本地化的无 chord 文案。布局页详情栏标题、引导、帮助页速查表和首次启动引导则显示当前 prefix（macOS 转成 `⌘`/`⌥`/`⌃`/`⇧` 符号）。

- `prefix` `<绑定键>` → 触发该绑定。合法绑定键共 85 个：数字 `0-9`、字母 `a-z`、功能键 `F1`–`F24`、命名键（`Space`、`Enter`、`Tab`、方向键、`Home`/`End`、`PageUp`/`PageDown`、`Insert`、`Delete`、`Backspace`）和 OEM 标点（`;`、`/`、`` ` ``、`[`、`\`、`]`、`'`、`,`、`.`、`-`、`=`）；动作 chord 选择器也提供这 85 个键。
- macOS 运行时只把 26 个字母、10 个数字、11 个 OEM 标点、`Space` 和 `Enter` 映射为 chord；其它键不能触发 chord（`Esc`/`Tab`/`Backspace` 静默取消等待，其余未映射键被吞掉且等待继续）。动作 chord 选择器在 macOS 上仍列出全部 85 个键。
- 绑定键和动作 chord 会做规范化：转小写，并把 `:`→`;`、`?`→`/`、`~`→`` ` ``、`{`→`[`、`}`→`]`、`|`→`\`、`"`→`'`、`<`→`,`、`>`→`.`、`_`→`-`、`+`→`=`。动作 chord 不能是 `esc`；配置校验拒绝重复的动作 chord、动作 chord 与绑定键冲突，以及绑定之间规范化后冲突；默认动作 chord 若被显式动作或绑定占用，会自动移除。
- 变体按声明顺序两轮匹配：两轮都要求 profile 中列出的显示器按 label 匹配。先找第一个 profile 显示数与当前物理屏数相等且全部匹配的变体；没有则找第一个 profile 显示数严格少于物理屏数（多余物理屏忽略）且其显示器全部匹配的变体。需要更多显示器的变体直接跳过。多个满足时取声明顺序第一个，不要求唯一。
- 免费版只考虑 profile 为「第一个单屏 profile」的变体；若配置里没有单屏 profile，则所有绑定都没有匹配变体。非保留绑定按编译顺序计数（未匹配项与 follower 展开项也占位），有匹配变体的第 10 个及之后在免费版会被锁定，触发时只记日志。

按下后：

- 没有匹配变体：记日志；如果配置中仍有该绑定，按静默提示规则显示「当前显示器无匹配的变体」。没有任何动作或绑定匹配的 chord 只记日志。
- 已经在运行的应用窗口被**移动**到目标槽位；没启动的应用按变体的启动方式启动。
- 触发后该绑定成为「当前布局」（current layout）；`prefix+r`、`prefix+n/p/l`、`prefix+w` 等动作都以当前布局为准。Windows 在正常完成的放置轮结束后总会记录布局；macOS 只有至少确认一个窗口落入槽位才记录，否则恢复之前的绑定归属并保留旧布局。

---

## prefix 被占用怎么办

如果 prefix 无法注册——组合被别的应用（AutoHotkey 脚本、OneNote、企业微信、QQ 截图等）占用，macOS 缺少辅助功能权限，或其它解析/注册失败——引擎进入 **Disabled** 状态：

- 托盘图标变为 **红警告**。
- 托盘提示和系统通知会区分原因：窗口访问可用时（Windows 始终如此）提示 prefix 已被占用，并引导右键托盘 →「重试 prefix」；macOS 没有辅助功能权限时提示到「系统设置 → 隐私与安全性 → 辅助功能」勾选 gmux。从 Disabled 恢复 Active 时也会发送就绪通知。
- 右键托盘 → **重试 prefix** 会对当前 prefix 重新注册；该菜单项只在 Disabled 时可用。
- macOS 缺权限时，后台每 2 秒检查一次授权，授权后自动重试注册，不必手动点菜单。
- 或者去「设置 → 快捷键」换一个不冲突的组合。
- 修改 prefix 后若新组合注册失败：原本是 Active 时，会先尝试恢复旧 prefix（Windows 弹错误消息框，macOS 只记日志）；恢复也失败，或原本已是 Disabled 时，进入/保持 Disabled。配置文件已经写入新值，但引擎在这次重载失败时继续保留旧配置。

---

## 高级：prefix 失活自愈

- **Windows**：常驻的低级别键盘 hook 偶发会被 Windows 在系统繁忙时静默卸载。引擎只在 `AwaitingChord` 阶段的 deadline 定时器到期时把 `silent_streak` 加 1（即等待期间没有收到任何键）；其它阶段的超时不计数，只要从 hook 队列取出过任一 chord，计数就会清零。计数达到 **2** 后，**下一次按下 prefix** 时先卸载旧 hook 再重新安装（随后进入等待），并把计数清零；重装失败只记日志。
- **macOS**：当事件 tap 被系统因超时或用户输入禁用（`TapDisabledByTimeout` / `TapDisabledByUserInput`）时，tap 回调会立即重新启用它；若因缺少辅助功能授权而无法创建 tap，则由每 2 秒一次的授权检查自动重试（见上节）。

这套自愈对用户透明，无需操作。

---

## 静默提示

对应设置页「快捷键 → **静默操作提示**」下的复选框「**按下热键无效果时弹出提示**」。默认开启（`[hotkey].silent_op_toast = true`），切换后立即写入配置并重载。

- 开启时，部分「动作没有效果」的路径会显示短提示卡片（有些带第二行说明），默认约 **2.5 秒**。例如：触发没有匹配当前显示器变体的绑定（「当前显示器无匹配的变体」）、没有活动布局时切换/拆分布局、拆分非叶子区域、未配置应用、应用选择无匹配、`prefix+o` 指定不存在的显示器、快速交换的前置条件不满足等。
- 同一种消息 3 秒内最多显示一次（按消息 key 去重，与占位符内容无关）；即便不显示，引擎也会写一条 `silent-op feedback` 日志。
- 卡片显示在锚定显示器的工作区中央：通常按「焦点窗口所在显示器 → 鼠标所在显示器 → 配置的默认显示器」选取；已打开的 `prefix+o` 选择面板的无匹配提示留在该面板所在显示器。
- 关闭开关后，上述静默提示都不再显示（日志保留），但静默提示路径之外的反馈不受影响：例如 `ax_permission_lost`、macOS 的 `show_desktop_unsupported`、无法返回目标显示器桌面或缺少「切换到桌面 N」快捷键（`desktop_unavailable`/`home_shortcut_required`，出现在 `prefix+a`、`prefix+t`、保存布局、临时交换等路径）、临时窗口失效（`open_temp_stale`）、保存布局成功/空快照（`snapshot_saved`/`snapshot_empty`）仍会直接显示。
- 即使开关打开，也有失败不会弹静默提示：`focus_region` 未选区域或槽位内没有窗口（只记日志）；`split_region` 遇到太小无法拆分的区域（不会弹「区域太小」，而是锁定为 Replace 模式打开应用选择器；若完全没有配置应用则显示 `split_no_apps` 提示）；免费版被锁定的第 10 个及之后绑定；没有任何动作或绑定匹配的 chord（只记日志）。

---

## 与设置窗口的交互

- 设置窗口聚焦且没有处于引擎的键盘捕获状态时，`F1` 会打开「帮助」页；只有「关于」（`/about`）和「开源软件许可证」（`/oss`）两页不响应，其它页面（包括首次引导）都会跳转。
- 默认动作 `prefix+?`（与 `/` 等价）调用 `open_help`：设置窗口已存在时前置并导航到帮助页，未打开时会创建设置窗口并直接打开帮助页。等待期间按 `F1` 不会打开帮助：Windows 上它作为 `f1` chord 结束等待（有对应绑定则触发，否则只记日志）；macOS 上未映射的 `F1` 被事件 tap 吞掉，等待继续。
- **Windows**：设置窗口的 WebView2 持有焦点时，系统不会向 gmux 的低级别键盘 hook 派发键盘回调（但全局热键仍会触发），所以引擎在进入/退出已布防的键盘交互（prefix 等待及随后的选区/列表/应用选择/交换等阶段）时发送 `engine://prefix-capture` 事件，设置页在捕获阶段接管按键：
  - `Shift`/`Ctrl`/`Alt`/`Meta`（左右）、`CapsLock`、`NumLock`、`ScrollLock` 这些修饰/锁定键直接放行，等待或选择继续；
  - 其它按键会阻止默认行为：能映射为虚拟键的物理键码（字母、数字、`F1`–`F24`、命名键、OEM 标点；不含数字小键盘）按 US 布局转成虚拟键（附带 Shift 状态），通过 `feed_prefix_key` 送进引擎同一套输入状态机；
  - 无法映射的物理键码会被吞掉但不转发，等待最终由超时结束；窗口失焦时设置页停止捕获；转发后若引擎返回的布防快照为 false（或收到引擎的退出事件），设置页也停止捕获。
- **macOS**：键盘捕获完全由进程级事件 tap 负责，设置页的按键转发在 macOS 上不生效（`normalize_key` 始终返回 `None`，`feed_input_key` 为空操作）；等待期间 `F1` 被 tap 吞掉，等待继续。
