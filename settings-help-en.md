---
title: gmux Settings Help
---

# gmux Settings Help

> **Language** · [中文](settings-help-zh.md) · **English** · [日本語](settings-help-ja.md)

This document explains gmux's core concepts from the perspective of the **Settings window**, plus the usage and effect of every built-in hotkey. Open the tray icon → "Settings" to find every page mentioned below.

The sidebar, top to bottom: **Displays / Profiles / Layouts / App Match / Hotkeys / System / License / Help** (App Match appears on Windows; License appears on builds with license activation). These pages match the workflow "tell gmux which displays I have" → "group displays into named profiles" → "write layouts for those profiles and bind them to hotkeys" → "tweak the trigger keys".

---

## 1. Key concepts

Everything gmux does revolves around five concepts. They depend on each other like this:

```
Display ── registered into ──▶ Profile
                                 ▲
                                 │ references
                                 │
Binding ── contains many ──▶ Variant
                                 │
                                 └── references ── layout category + slot
                                 └── references ── app
```

Trigger order: **press the binding's hotkey → the engine picks one variant matching the current displays from that binding's variants → the apps declared in that variant are placed into the corresponding slots**.

---

### 1. Display

Corresponding settings page: **Displays**.

A "Display" is gmux's named registration for a physical screen. On the very first launch after install, gmux auto-detects every connected display and registers them.

Each display record contains:

| Field | Meaning |
|---|---|
| `id` | Physical ID (EDID serial + model); used to distinguish multiple displays of the same model. `__PRIMARY__` is the placeholder for "the current OS primary". |
| `name` | The name you give it (e.g. `main`, `vertical`, `laptop`); display profiles and variants reference this name. |
| `orientation` | Orientation: `landscape` / `portrait`. |

**Why register a name instead of using the physical ID directly**: after a hardware swap or display replacement, register a display with the same name and every reference still works. The same display rotated counts as a different record (you can register a landscape and a portrait version separately).

Page actions:

- **Re-detect**: refresh the connected physical display list, briefly drawing each display's number on its surface to help you identify them.
- **Hide display numbers**: manually dismiss that number OSD.
- **Unnamed card → Register**: type a name and save; the display moves into the "registered" section.
- When **referenced by some display profile**, the card cannot be edited or deleted directly; unbind on the Display Profiles page first.

---

### 2. Display Profile

Corresponding settings page: **Display Profiles**.

A "Display Profile" = an ordered set of registered displays, representing a single **physical usage environment**. For example:

- `solo` — primary display only
- `home` — primary + portrait display on the right
- `office` — left display + primary + laptop on the right

Every binding's variant must hang off some profile. When firing a binding, the engine picks the variant whose profile matches the **currently connected displays**.

Each profile record contains:

| Field | Meaning |
|---|---|
| `name` | Profile name (e.g. `home`) |
| `displays` | Ordered list of displays, persisted in drag order; the number you see in the UI is the list index |
| `first_as_default` | Treat the first display in the list as the "default display" (requires the profile to exactly match the current physical displays); used as the fallback anchor for the prefix+w / prefix+a / prefix+o panels and silent hints (after the focused window's display and the cursor's display), for the default split target, and as the target of `prefix+m N Enter` |
| `quick_swap` | Optional pair of displays used by the prefix+mm hotkey for swapping |

Page actions:

- **New display profile**: drag a set from the registered-displays pool into the preview area; reorder them to match physical placement.
- **Drag profile cards to reorder**: determines the order in which display profiles appear in the OSD list.
- When loading config the engine compares against currently connected physical displays. Matched profiles show as "online"; otherwise a lock icon explains which binding references them and that they're temporarily uneditable.

---

### 3. Binding

Corresponding settings page: **Layouts** (each item in the left column is a binding).

A "Binding" = a **hotkey** + description + a set of variants. The binding's key is any single key from the chord picker — a digit `0-9`, a letter `a-z`, a function key `F1`–`F24`, a named key (`Space`, `Enter`, `Tab`, arrows, `Home`/`End`, …), or OEM punctuation (`;` `/` `[` `]` …); 85 in all. (Digits and letters show by default; F-keys, named keys, and punctuation live in collapsed sections of the picker.) Pressing `prefix + <key>` fires it (the default prefix is `Ctrl+M`, so it's something like `Ctrl+M 1` / `Ctrl+M a`). The picker still lists all 85 keys on macOS, but the runtime event tap only maps letters, digits, the 11 OEM punctuation keys, Space/Enter, etc. into chords; macOS config parsing also rejects arrows, Backspace, F13–F24, and similar keys.

Each binding contains:

| Field | Meaning |
|---|---|
| `id` | Trigger key, e.g. `1` or `a` |
| `description` | Binding description (the title shown in the left column, e.g. "Dev", "Meeting", "Single-display reading") |
| `variants` | One or more variants; the engine picks one to run based on the current display configuration |

Page actions:

- **New binding**: enter a description + pick a trigger key. Already-used trigger keys are greyed out in the picker.
- **Delete binding**: removes the binding along with all its variants; the trigger key becomes available again.
- **Rename**: the ✎ icon at the top right edits description; the trigger key stays the same.
- **Reorder the left column**: sets the base order of bindings in the prefix+w list. Recently used layouts float to the front (LRU); everything else keeps this order.

The free tier is capped at **9 bindings**; beyond that requires upgrade or trial.

---

### 4. Variant

Corresponding settings page: **Layouts** (the "variant cards" in the right-hand detail area).

A "Variant" = the concrete layout description for the same binding **under a particular display profile**. One binding can hold multiple variants, each tied to a different profile, and the engine auto-selects based on the currently connected displays.

> Example: the binding "Dev" can carry three variants — dual-display `home` uses the left display for IDE and the right for docs; triple-display `office` uses left for IDE / middle for Chrome / right for Slack; single-display `solo` uses the primary fullscreen for IDE. When you take the laptop out, only `solo` matches, and `Ctrl+M 1` runs the solo variant.

Each variant contains:

| Field | Meaning |
|---|---|
| `profile` | The display profile this variant is bound to |
| `categories` | The **layout category** assigned to each display in the profile (landscape / portrait each have 12 built-in categories + the universal `full`) |
| `regions` | App-to-slot mapping: which app goes into which slot of which display |

**Layout category + slot** is a geometry template:

- The category determines how a display is divided (e.g. `quad_h` = four quadrants, `halves_h` = left/right halves, `thirds_v` = three vertical bands).
- A slot is the name of one sub-region after dividing (e.g. `tl/tr/bl/br`, `left/right`, `top/middle/bottom`).
- One display picks one category, and the category determines what slots are available to fill.
- 25 built-in categories total (landscape 12 + portrait 12 + universal `full`); not customizable — keeping them fixed lets the GUI editor always "recognize" the config.

Page actions:

- **Attach a display profile**: in the binding detail area click +, create a variant; pick a profile → assign a category to each display → drag apps into slots.
- **Edit**: the "Edit" icon at the top right of a variant card opens the drawer.
- The currently active variant is marked "Active" on its card; variants that don't match the currently connected displays are marked "Not matched".
- Apps can be picked from the "registered" section, or from the system Start Menu / UWP list; the first time an app is picked it's auto-recorded into the apps registry.

Free-tier limit: each variant can only involve one display; multi-display variants require Premium.

---

### 5. The whole thing in one paragraph

> **Which displays a machine has → register them as "Displays"**.
> **A few displays form one usage environment → name it as a "Display Profile"**.
> **Want a hotkey for one work posture → create a "Binding"**.
> **Same binding does different things in different profiles → write multiple "Variants"**.
> **Each variant describes how each display is divided and who goes where → category + slot + app**.

---

## 2. System preset hotkeys

Corresponding settings page: **Hotkey** (sections in order: "Prefix key", "Silent action hint", "Action chords", "Advanced"; "Advanced" is collapsed by default).

gmux is a **prefix + chord** system: press prefix first to enter "wait for second key" state, then press a key to fire an action. Prefix defaults to `Ctrl+M`; every built-in action requires prefix first.

> The "Settings → Hotkeys" page lets you change prefix, change or clear each action's second key, and adjust timeouts and advanced options; the values listed below are the **first-launch defaults**. Changes are written to the config and reloaded immediately — no restart needed.

> **Each item has its own detailed doc** describing every possible usage branch, cancel condition, and rejection condition. Click the action name in the table below to jump.

### 2.1 Prefix

| Setting | Default | Effect |
|---|---|---|
| [`prefix`](hotkeys/prefix-en.md) | `Ctrl+M` | The master switch that enters "wait for chord" state |
| Allow Win key as modifier | Off | Windows only; tick to allow Win as a prefix modifier (macOS uses Command / Option / Control / Shift and hides this option) |
| PREFIX timeout | 2000 ms | Max time to wait for the second key after prefix; settings floor 500 ms, macOS runtime cap 10000 ms (no upper cap on Windows) |

**How to change**: in "Hotkeys → Prefix key", click the edit button and press a new combination to save. The Settings capture requires at least one modifier: Ctrl / Alt / Shift on Windows (Win after ticking the box), Command / Option / Control / Shift on macOS; bare letters or digits are rejected. Changes take effect immediately, no restart needed.

> Tip: if the tray icon turns red, the prefix is not active — on Windows the combination is usually grabbed by another app; on macOS it may also mean the Accessibility permission is missing. Pick a different combination or deal with the offender, then click "Retry prefix" in the tray; on macOS gmux also retries automatically every 2 seconds once permission is granted.

Full doc: [hotkeys/prefix-en.md](hotkeys/prefix-en.md)

### 2.2 Trigger a binding

After pressing prefix, type the binding key to fire the corresponding layout:

| Key sequence | Effect |
|---|---|
| `prefix` `<binding key>` | Fires `bindings.<key>` (`0-9`, `a-z`, `F1`–`F24`, a named key, or OEM punctuation) — the engine picks the first variant matching the current display set and places windows accordingly |

The engine first matches a variant whose profile exactly matches the current display set, then a strict subset match (ignoring extra displays); variants that need more displays or don't match are skipped. The free tier only considers the first single-display profile; the 10th and later configured bindings are locked (unmatched configured bindings still consume an index), while synthetic snapshot bindings neither count nor get locked.

The binding row in the Layouts left column always displays `⌃M·<key>` (that label does not follow a custom prefix); the Help page uses the current prefix. For details on binding-trigger semantics (including prefix-mode cancellation and pass-through) see [hotkeys/prefix-en.md](hotkeys/prefix-en.md).

### 2.3 Layout navigation actions

Page section: "Hotkeys → Action chords → Layout navigation".

| Action | Default key | Full sequence | Effect |
|---|---|---|---|
| [`next_layout`](hotkeys/next-layout-en.md) | `n` | `Ctrl+M n` | Cycle forward through usable configured layouts and in-memory snapshots in original order; every step needs a full `prefix+n` |
| [`prev_layout`](hotkeys/prev-layout-en.md) | `p` | `Ctrl+M p` | Cycle backward through the same sequence; every step needs a full `prefix+p` |
| [`last_layout`](hotkeys/last-layout-en.md) | `l` | `Ctrl+M l` | Toggle between the two most recently successfully recorded configured layouts, snapshots, or temporary tiling scenes (a temporary scene bounces to and from the scene before it) |
| [`list_layouts`](hotkeys/list-layouts-en.md) | `w` | `Ctrl+M w` | List configured layouts and snapshots; hjkl select, Tab toggles Recent/Original order, Space toggles detail, `/` search (pinyin supported), x deletes a snapshot, Enter confirms |
| [`list_apps`](hotkeys/list-apps-en.md) | `a` | `Ctrl+M a` | OSD groups windows by app; Enter tiles all windows of that app; x closes windows, d minimizes windows (card removed, OSD stays open); `/` search |
| [`tile_recent`](hotkeys/tile-recent-en.md) | `t` | `Ctrl+M t` | Tile the N most recently used windows across displays; within 1 s press digit 1–9 (0 = 10), Enter for the default, or Esc to cancel |
| [`save_layout`](hotkeys/save-layout-en.md) | `s` | `Ctrl+M s` | Save the current arrangement as an in-memory snapshot (lost on restart), added to prefix+n/p/l and prefix+w navigation; an empty capture creates no snapshot but still consumes a sequence number |

Notes:

- `list_layouts` and `list_apps` share `layout_list_timeout_ms` (default 30000 ms) as the OSD maximum display time; both support hjkl navigation and timeout close — see each doc for mouse-click semantics.
- `list_apps` needs Accessibility permission on macOS; before collecting windows it unconditionally settles every display back to its own home desktop (on failure it shows the home-desktop failure toast and does not open the OSD).
- `tile_recent`'s default count comes from `[engine] recent_tile_count`: `"auto"` (default) gives 3/4/5 for 1/2/3 displays, 5 for 4 displays, and the display count for 5+; it can also be a fixed 1–10 value. The tiling result becomes a temporary layout.

### 2.4 Region operation hotkeys

Page section: "Hotkeys → Action chords → Region operations".

A "region" = one slot of one display in the current variant. For example, the top-left of a four-quadrant layout, or the left half of a left/right split. Besides entering a number with `prefix+q` (digits preview, Enter or timeout commits, a second `q` enters multi-digit input for ≥10), you can also left-click a window in the current layout to select its region silently (no OSD).

A selected region is not a hard prerequisite for every action: `prefix+g` requires a selected region with a window; `prefix+f / z / x / d` default to region 0 when nothing is selected; `prefix+c` uses the default split target (the largest visible region on the default display).

| Action | Default key | Full sequence | Effect |
|---|---|---|---|
| [`show_regions`](hotkeys/show-regions-en.md) | `q` | `Ctrl+M q <digit>`, `Ctrl+M q q <digits> Enter`, or `Ctrl+M q <action key> <digit>` | Paint every region's number on screen; digits preview/commit selection, `q` enters multi-digit mode, an action key terminates input and runs that region action immediately on that region |
| [`cycle_region`](hotkeys/cycle-region-en.md) | `f` | `Ctrl+M f` | In the selected region (or region 0), pick a window of the current app: by default a thumbnail grid pops up (`cycle_region_mode = grid`), hjkl selection and Enter to place; it can switch back to sequential rotation (`sequential`), whose session window `cycle_timeout_ms` defaults to 3000 ms |
| [`fullscreen`](hotkeys/fullscreen-en.md) | `z` | `Ctrl+M z` | Temporarily fullscreen the selected region; press again to restore (one fullscreen per display within the same binding + variant) |
| [`focus_region`](hotkeys/focus-region-en.md) | `g` | `Ctrl+M g` | Restore the selected region's window (unminimize / unmaximize / exit native fullscreen), activate it, and move the cursor to the title bar; does not move the window into the region rectangle; success also records it for `prefix+t` recents |
| [`split_region`](hotkeys/split-region-en.md) | `c` | `Ctrl+M c` then app picker | Split or replace the selected region (or default target) with an app; default mode comes from `split_default_mode` (default split, Tab toggles temporarily); a too-small region forces replace |
| [`open_window`](hotkeys/open-window-en.md) | `o` | `Ctrl+M o` then app picker | Pick an app on the current/specified display and place its window temporarily on a neighbouring display (no region slot); default size is 75% of the target display's work area (`open_window_percent`, 50–100); the window enters the `prefix+o` temporary open layer |
| [`close_window`](hotkeys/close-window-en.md) | `x` | `Ctrl+M x` | Close the selected region's (or region 0's) current window; Windows sends `WM_CLOSE`, macOS presses the AX close button; an active `prefix+o` temporary layer takes precedence on the stack top |
| [`collapse_region`](hotkeys/collapse-region-en.md) | `d` | `Ctrl+M d` | Reclaim the selected region (or region 0) and minimize its window (Windows `SW_MINIMIZE`, macOS `AXMinimized`) — does not close it; region occupancy is reclaimed immediately, split children merge, and the window can be restored from the taskbar/Dock but layout occupancy is not restored automatically |

Notes:

- When a snapshot scene has a live layout (its in-memory scene), `show_regions`, `fullscreen`, `focus_region`, `split_region`, `close_window`, `collapse_region`, and `swap_regions` work like an ordinary layout (adjustments live in the in-memory scene; `prefix+r` resets to the saved snapshot); `cycle_region` works on snapshot scenes that have a live layout; an active `prefix+o` temporary open layer can still be handled with `x` / `d`.
- The `cycle_region` row has a "Window picker mode" dropdown (`[hotkey] cycle_region_mode`, default `grid`; "Grid" / "Sequential"); the `cycle_timeout_ms` field only appears in sequential mode. Both modes share the same candidate filtering and MRU ordering; the grid panel's auto-close time shares `layout_list_timeout_ms` with `prefix+w`.
- Periodic reclamation is driven by `region_cleanup_interval_ms` (default 1000 ms): regions whose windows are dead are always reclaimed; a minimized split child is merged when its root subtree still has a normal window; minimizing an entire lone top-level region does not trigger reclamation.

### 2.5 Display and other actions

"Displays" group (page section: "Hotkeys → Action chords → Displays"):

| Action | Default key | Full sequence | Effect |
|---|---|---|---|
| [`swap_displays`](hotkeys/swap-displays-en.md) | `m` | `Ctrl+M m m`, `Ctrl+M m <digit><digit>`, `Ctrl+M m <digit> Enter`, `Ctrl+M m <digit> o`, or `Ctrl+M m s s`, `Ctrl+M m s <digit> Enter`, `Ctrl+M m s <digit><digit>` | Swap the entire layout between two displays: `mm` quick swap (uses configured `quick_swap`, otherwise physical displays 0/1), two digits swap directly, digit+Enter swaps with the default display, digit+o sets a sticky target and opens the `prefix+o` picker on that display; the `s` prefix (`s s`, `s <digit> Enter`, `s <digit><digit>`) swaps all swappable windows between two displays (layout untouched; the visibility threshold is configurable on this page) |
| [`swap_regions`](hotkeys/swap-regions-en.md) | `e` | `Ctrl+M e` | Swap the current and previous selected regions; with exactly two regions, swap directly. Empty app associations also swap. Supports configured layouts, `prefix+a/t` temporary layouts, and snapshot scenes (a snapshot swaps the live occupants, leaves z on the original region, and does not modify the saved snapshot). |

"Other" group (page section: "Hotkeys → Action chords → Other"):

| Action | Default key | Full sequence | Effect |
|---|---|---|---|
| [`show_desktop`](hotkeys/show-desktop-en.md) | `space` | `Ctrl+M Space` | System-level show desktop / restore: Windows uses Shell COM `ToggleDesktop`; macOS first settles all displays to their home desktops (on failure aborts without sending F11), then synthesizes F11 (needs Accessibility permission) |
| [`restore`](hotkeys/restore-en.md) | `r` | `Ctrl+M r` | Re-run the current configured layout or snapshot; clears the current scene's selection, the current binding's temporary fullscreen flags and live layout (both configured layouts and snapshot scenes; a snapshot resets the live layout and re-matches against the saved snapshot), and the global cycle session; skipped for `prefix+a` / `prefix+t` temporary layouts |
| [`open_help`](hotkeys/open-help-en.md) | `?` | `Ctrl+M ?` | Open the Settings window's Help page (focus and navigate if already open); `?` normalizes to `/` in the engine, no Shift required |

Notes:

- With the Settings window focused, `F1` jumps to the Help page; except on `/about`, `/oss`, and during prefix capture.
- `show_desktop` clears the `prefix+o` temporary open layer first; `restore` also clears it on trigger even if restoration is then skipped or rejected.
- `swap_displays` works on configured layouts, snapshots, and temporary layouts; snapshots rewrite the saved display ownership and apply it to the live scene (live split/swap/empty-slot adjustments are kept) before resubmitting. The `s` prefix is a window-level swap; it does not depend on the current layout/scene and creates no snapshot.

### 2.6 Advanced settings

"Hotkeys → Advanced" is collapsed by default and holds timeouts, the launch concurrency cap, and the following behaviour options (the `cycle_region_mode` dropdown and the `cycle_timeout_ms` field live in the `cycle_region` row under Region operations and are listed here too):

| Setting | Default | Effect |
|---|---|---|
| Window cycle timeout (`cycle_timeout_ms`) | 3000 ms | Sequential mode only: session window for `prefix+f` to cycle windows in the same region (settings floor 500 ms); the field appears in the `cycle_region` row only when the window picker mode is `sequential`; not used by next/prev |
| LAYOUT LIST OSD duration (`layout_list_timeout_ms`) | 30000 ms | Max display time for the `prefix+w` layout list, `prefix+a` app list, and `prefix+f` grid picker OSDs; settings floor 2000 ms, runtime floor 500 ms, macOS cap 10000 ms |
| Post-command input timeout (`input_timeout_ms`) | 3000 ms | Key timeout for `prefix+q` region selection and `prefix+m` display swap; resets on each key during region selection, but not after the first digit in the swap stage; floor 500 ms, macOS cap 10000 ms (no cap on Windows); legacy alias `region_input_timeout_ms` is still read |
| Region cleanup probe interval (`region_cleanup_interval_ms`) | 1000 ms | Interval for periodically probing and reclaiming stale regions (dead windows are always reclaimed; minimized split children merge when a sibling is normal); settings floor 200 ms |
| Launch concurrency limit (`max_parallel_launches`) | 0 (auto) | How many apps to cold-start in parallel for one binding trigger; 0 = auto-compute by CPU, 1–32 = fixed |
| Window picker mode (`cycle_region_mode`) | `grid` | How `prefix+f` (including the `prefix+q` one-shot path) picks a window: `grid` pops up a thumbnail grid / `sequential` rotates to the next candidate on each press; the dropdown is in the `cycle_region` row under Region operations; only these two values are accepted |
| Open size (target display) (`open_window_percent`) | 75% | Size of the `prefix+o` window as a percentage of the target display's work area (50–100; 100 = fill) |
| App picker default mode (`split_default_mode`) | `split` | Default mode of the `prefix+c` app picker: `split` divides the region / `replace` swaps the window in place; Tab toggles temporarily while picking; a region too small to split forces `replace` |

> `picker_timeout_ms` (default 10000 ms, floor 500 ms, macOS cap 10000 ms) is used by the `prefix+c` / `prefix+o` app pickers and can only be edited in the config file — the Settings page has no input for it.

### 2.7 Silent action hint

"Hotkeys → Silent action hint" is on by default: when a hotkey is pressed but preconditions are not met (e.g. no available layout, split has no apps or needs a layout first, no apps to open for a window, `prefix+m` swap preconditions not met), a short one-line hint appears in the center of the anchored display's work area (focused window's display → cursor's display → configured default display), so you don't think "nothing happened" when it was silently dropped. The same hint appears at most once every 3 seconds; when off, these silent paths only log.

Not every failure is controlled by this switch: Accessibility permission revoked, macOS show-desktop unavailable, home-desktop return failure / missing shortcut, temporary window changed, snapshot save / empty capture / no restorable windows, etc. are still shown directly. A too-small region for `prefix+c` no longer emits a "region too small" hint; it locks to `replace` and opens the picker.

### 2.8 One-click reset to defaults

The "Reset to defaults" button at the top right of the Hotkeys page resets prefix, the 5 timeout fields (`timeout_ms`, `cycle_timeout_ms`, `layout_list_timeout_ms`, `input_timeout_ms`, `region_cleanup_interval_ms`), and all 20 action chords back to their first-launch defaults (it also removes the deprecated `region_input_timeout_ms`). Other settings such as the silent-hint toggle, `cycle_region_mode`, `open_window_percent`, `split_default_mode`, and `picker_timeout_ms` are left unchanged. If a default would collide with an existing binding key, the reset is refused with the conflicts listed so you can re-key manually first.

---

## 3. Other settings pages, briefly

| Sidebar entry | Main effect |
|---|---|
| **App Match** (Windows sidebar) | View each registered app's launch method and window-matching signal; re-match after a window's shape changes |
| **System → Language** | Change the UI language (follow system / 中文 / English / 日本語) |
| **System → Engine** | Toggle auto-spawn when a window slot lacks windows; adjust the snapshot visibility threshold and recent window tile count |
| **System → Logs** | Set log level, directory, rotation policy; export the diagnostics zip |
| **License** (builds with license activation, e.g. macOS) | View license/trial state and activate or renew |
| **Help** | Quick reference for the current prefix, visible bindings' trigger keys, and all enabled action chords grouped by action (click to open each doc) — handy after editing hotkeys |

---

## 4. Config file location

Every GUI change ultimately lands in one TOML:

```
%APPDATA%\gmux\config.toml
```

Editing this file directly and triggering **Tray → Reload config** also works; the GUI is "another entry point", not the only path. The config can be synced via git / Dropbox, but the EDID serials in `display_profiles` are **machine-specific** — across machines you need to re-detect displays or pre-assign matching `name`s on both machines.