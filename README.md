# gmux — documentation site

This repo is the **source for the gmux documentation site**, published via GitHub Pages at:

→ **<https://gzhajimi.github.io/gmux/>**

Visit the site for install instructions, the full user guide, FAQ, and privacy policy.

---

## What is gmux?

A scene-based window manager for Windows and macOS — the next level of window management. Press `Ctrl+M` + a key: windows snap into place, missing apps fill in, and running apps are reused as-is.

场景式窗口管理器（Windows 和 macOS）—— 窗口管理器的进阶版。按 `Ctrl+M` + 一个键：窗口自动归位、应用自动补位，已在运行的应用直接复用。

The product itself, install channels, and full configuration reference live on the site linked above.

---

## Repo layout

| Path | Purpose |
|---|---|
| `index.md` | Site homepage |
| `settings-help-{zh,en,ja}.md` | Five core concepts, every built-in hotkey, settings-window walkthrough |
| `hotkeys/<chord>-{zh,en,ja}.md` | Per-hotkey deep dives |
| `faq-{zh,en}.md` | Common questions and troubleshooting |
| `privacy-{zh,en}.md` | Privacy policy |
| `_config.yml` | Jekyll config (theme: `minima`) |

---

## Contributing to the docs

Found a typo, broken link, or unclear sentence? PRs welcome — every page is plain Markdown.

Bug reports and feature requests for **the app itself** also go to [Issues](https://github.com/gzhajimi/gmux/issues); there is no separate tracker.

---

## License

The site content in this repository is released under the [MIT License](LICENSE) (defaults to MIT if no `LICENSE` file is present). The gmux binary is distributed under its Microsoft Store terms.
