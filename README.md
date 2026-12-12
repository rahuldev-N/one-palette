<div align="center">

# OnePalette

### One color theme for every terminal and code editor you use

Design one palette, check that it is easy to read, and export it to **Windows Terminal, VS Code, Bash, Zsh, Alacritty, Kitty, WezTerm, Ghostty, Xresources and CSS** in one click.

[![License: MIT](https://img.shields.io/badge/license-MIT-7aa2f7.svg)](LICENSE)
![No install](https://img.shields.io/badge/install-none-9ece6a.svg)
![Works offline](https://img.shields.io/badge/works-offline-bb9af7.svg)
![Single file](https://img.shields.io/badge/size-1%20HTML%20file-e0af68.svg)
![Export targets](https://img.shields.io/badge/exports-10%20tools-f7768e.svg)

<img src="screenshots/demo.gif" alt="OnePalette demo: the page recolors itself while switching between Tokyo Night, Dracula, Catppuccin, Nord, Gruvbox, Rose Pine, Kanagawa and GitHub Light" width="900">

[**Open the live tool**](https://rahuldev-n.github.io/one-palette/) · [Features](#features) · [Quick start](#quick-start) · [Supported tools](#supported-tools) · [Screenshots](#screenshots) · [How to install a theme](#how-to-install-your-theme) · [FAQ](#faq)

</div>

---

## Why OnePalette?

Setting up a nice-looking dev environment usually means hunting for the same theme in ten different formats, copying hex codes by hand, and discovering later that your comments are unreadable. OnePalette fixes that:

- **One palette, ten config files.** Change a color once and every export updates.
- **Readable by default.** A built-in WCAG contrast meter shows which colors are hard to read, and one click fixes them.
- **No install, no account, no tracking.** It is a single HTML file that runs in your browser, even offline.

## Features

| | |
|---|---|
| 🎨 **16 famous presets** | Tokyo Night, Dracula, Nord, One Dark, Catppuccin Mocha, Gruvbox, Solarized Dark and Light, Monokai, GitHub Dark and Light, Rose Pine, Night Owl, Everforest, Kanagawa, Matrix |
| 🪄 **Theme from one color** | Pick your brand color and get a balanced dark or light theme around it |
| 🎲 **Random themes** | One click for a fresh, usable palette |
| ✏️ **Edit every color** | Color picker or type a hex code, with input validation |
| 👀 **Live preview** | A realistic terminal, VS Code window and all 16 ANSI colors. The whole page repaints in your theme |
| ✅ **Contrast checker** | WCAG AA meter for every color, plus auto-fix |
| 📦 **10 export formats** | Copy or download ready-to-paste config |
| 🔤 **Font choice** | JetBrains Mono, Fira Code, Cascadia Code, Consolas, Menlo |

## Quick start

**Fastest way:** open **https://rahuldev-n.github.io/one-palette/** and start. Nothing to install.

**Run it yourself:** no build step and no dependencies.

```bash
git clone https://github.com/rahuldev-N/one-palette.git
cd one-palette
```

Then open `index.html` in any modern browser (double-click it, or drag it into Chrome, Edge or Firefox).

1. Pick a preset or build a theme from one color.
2. Tweak colors until the readability meter is happy.
3. Choose your tool under **Export**, then **Copy** or **Download file**.

## Supported tools

| Tool | Platform | Where the config goes |
|---|---|---|
| Windows Terminal | Windows | `settings.json` → `"schemes"` |
| VS Code | All | User `settings.json` (colors + syntax tokens + terminal ANSI) |
| Bash | Linux, macOS, WSL | `~/.bashrc` (24-bit colored prompt with git branch) |
| Zsh | Linux, macOS, WSL | `~/.zshrc` (prompt with git branch via `vcs_info`) |
| Alacritty | All | `~/.config/alacritty/alacritty.toml` |
| Kitty | Linux, macOS | `~/.config/kitty/theme.conf` |
| WezTerm | All | `~/.wezterm.lua` |
| Ghostty | Linux, macOS | `~/.config/ghostty/config` |
| Xresources | Linux (X11) | `~/.Xresources` (xterm, urxvt, st and others) |
| CSS variables | Web | Any stylesheet |

## Screenshots

<table>
<tr>
<td width="50%"><img src="screenshots/preview.png" alt="Live terminal and VS Code preview in the Dracula theme"><br><sub><b>Live preview</b>: terminal, editor and 16 ANSI colors</sub></td>
<td width="50%"><img src="screenshots/readability.png" alt="WCAG contrast meter for every color in the GitHub Light theme"><br><sub><b>Readability check</b>: WCAG contrast with auto-fix</sub></td>
</tr>
<tr>
<td width="50%"><img src="screenshots/export.png" alt="Export panel showing an Alacritty config generated from one seed color"><br><sub><b>Export</b>: ten formats, copy or download</sub></td>
<td width="50%"><img src="screenshots/mobile.png" alt="OnePalette on a phone screen in the Nord theme" width="260"><br><sub><b>Mobile</b>: works on small screens</sub></td>
</tr>
</table>

<details>
<summary>Full page screenshot</summary>

<img src="screenshots/full-page.png" alt="Full OnePalette page in the Catppuccin Mocha theme">

</details>

## How to install your theme

<details>
<summary><b>Windows Terminal</b></summary>

1. Open Terminal → **Settings** → **Open JSON file** (bottom left).
2. Paste the export inside the `"schemes": [ ... ]` list.
3. In `"profiles"` → `"defaults"`, add `"colorScheme": "Your Theme Name"`.
4. Save. Terminal updates instantly.
</details>

<details>
<summary><b>VS Code</b></summary>

1. Press `Ctrl+Shift+P` → **Preferences: Open User Settings (JSON)**.
2. Paste the export inside the outer `{ }`. Add a comma after the line above if needed.
3. Save.
</details>

<details>
<summary><b>Bash / Zsh prompt</b></summary>

Append the export to `~/.bashrc` or `~/.zshrc`, then run `source ~/.bashrc` (or `source ~/.zshrc`). Your terminal needs 24-bit color, which all modern terminals support.
</details>

<details>
<summary><b>Alacritty, Kitty, WezTerm, Ghostty, Xresources</b></summary>

The export panel shows the exact file path for each tool. For Kitty, save as `theme.conf` and add `include theme.conf` to `kitty.conf`. For Xresources, run `xrdb ~/.Xresources` afterwards.
</details>

## FAQ

**Does it send my data anywhere?**
No. Everything runs locally in your browser. The page only loads web fonts from Google Fonts; without internet it falls back to system fonts.

**Can I make a light theme?**
Yes. Use a light preset (GitHub Light, Solarized Light) or choose **Light** under "Build from one color".

**What do the contrast numbers mean?**
They are WCAG contrast ratios against your background. Text needs 4.5 or more to pass AA; comments are allowed 3 or more because they are meant to be quieter.

**Why does "Download file" not work?**
It works on the live site and when you open `index.html` yourself. Some embedded viewers block downloads; use **Copy** there.

## Project structure

```
one-palette/
├── index.html          # the whole app: HTML, CSS and JavaScript in one file
├── screenshots/        # images used in this README
├── CONTRIBUTING.md
├── CHANGELOG.md
└── LICENSE
```

## Contributing

Ideas, bug reports and new export formats are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), then open an issue or a pull request. Good first contributions: a new preset, a new export target (iTerm2, Neovim, tmux, Warp), or translation.

## License

[MIT](LICENSE). Free for personal and commercial use.

Preset palettes are based on the original open-source themes by their respective authors and are included for convenience.

---

<div align="center">

If OnePalette saved you some time, consider giving it a ⭐ so others can find it.

<sub>Keywords: terminal theme generator, VS Code theme generator, Windows Terminal color scheme, Alacritty theme, Kitty theme, WezTerm colors, Ghostty theme, Bash prompt colors, Zsh prompt theme, dotfiles, color palette generator, WCAG contrast checker</sub>

</div>
