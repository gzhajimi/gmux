---
title: gmux — scene-based window manager · the next level of window management
---

[中文](zh.md) · English · [日本語](ja.md) · [GitHub](https://github.com/gzhajimi/gmux)

# gmux

**A scene-based window manager for Windows and macOS — the next level of window management.**
Instead of placing windows one by one, press one key and the whole scene sets itself up: windows snap into place, missing apps fill in, and running apps are reused as-is.

## How it works

1. **Set up a scene** in gmux's settings UI — monitors, layout, apps, regions. All graphical, no config file to hand-edit.
2. **Press `Ctrl+M` + a key** — your chord (`1`, `2`, `q`, …).
3. **The whole scene lands** — windows snap into place and missing apps fill in; already-open apps are *reused* (moved), not relaunched.

## Get gmux

**Windows** — Core features are free forever · 30-day Premium trial.

[**Get gmux on the Microsoft Store →**](https://apps.microsoft.com/detail/9MWP3799MCLH)

**macOS** — Core features are free forever · Claim a Premium trial license free of charge for a limited time.

[**Get gmux for macOS →**](https://www.ugetai.com)

Claim it in the app.

**Windows system requirements:** Windows 10 build 17763 (1809) or later, 64-bit.

**macOS system requirements:** See the [official website](https://www.ugetai.com).

## See it in 30 seconds

A few clicks in the settings UI configure a binding that fills your main display with Notepad: pick the monitor, choose a layout, drop an app into a region.

`Ctrl+M` then `1` → Notepad fills your main monitor. Press it again → the same window is moved, not relaunched.

**Your config is portable.** Everything you set up in the UI is saved as a plain-text TOML file. You never have to write it by hand, but it's plain text — back it up, sync it across machines with git / Dropbox / OneDrive, and reuse it on a new PC:

```toml
[bindings.1]
description = "Notepad fullscreen"
[[bindings.1.variants]]
profile = "solo"
categories = { main = "full" }
regions = [{ on = "main", slot = "maximize", app = "notepad" }]
```

## Why gmux

**The next level of window management.** A regular window manager asks you to place windows one by one; gmux sets up the whole scene with one key: windows snap into place and missing apps fill in.

- **One key, the whole scene** — instead of placing windows one by one, press one key and every window snaps into place while missing apps fill in.
- **Switching doesn't close your apps** — running apps are reused as-is, missing apps launch automatically, and windows outside the scene stay put; closing a window is a separate, explicit action.
- **Multi-monitor aware** — the same scene matches its layout to the display setup you're on.

And the small things that make it easy to live with:

- **Graphical setup** — pick monitors, layouts, apps, and hotkeys in the settings UI; no config file to hand-edit.
- **Prefix key** — `Ctrl+M` + one key keeps the rest of the keyboard shortcuts free.
- **Portable config** — saved as plain-text TOML you can back up and sync across machines.
- **No account, no telemetry, no cloud sync** — no gmux account needed (Store purchases and trials are handled by your Microsoft account).

## Free vs Premium

**Free** — forever, no ads, no telemetry, no account required: up to 9 bindings, one display profile, single-display variants.

**Premium** — one-time purchase, lifetime license: unlimited bindings, unlimited profiles (home / office / travel), multi-display variants.

**Windows — 30-day Premium trial** — the first time you hit a Premium feature, a dialog offers Trial / Buy / Stay free. No signup. One trial per machine.

**macOS — claim a Premium trial license free of charge for a limited time** — claim it in the app.

## Documentation

- [User guide](settings-help-en.md) — five core concepts, every built-in hotkey, settings walkthrough
- [FAQ](faq-en.md) — hotkey not firing, multi-monitor IDs, cross-machine sync
- [Privacy policy](privacy-en.md)

## Feedback

Bug reports, feature requests, and config questions all go through [GitHub Issues](https://github.com/gzhajimi/gmux/issues) — that way other users can find the same answers.

---

The Windows version of gmux is distributed under its Microsoft Store terms. The macOS version is available from the [official website](https://www.ugetai.com). This documentation site is published under the [MIT License](LICENSE).
