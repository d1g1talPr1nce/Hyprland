<div align="center">

```
 ╭─────────────────────────────────────────────╮
 │                                             │
 │        ❄   M I D N I G H T   I C E   ❄      │
 │                                             │
 │         hyprland  ·  arch  ·  wayland       │
 │                                             │
 ╰─────────────────────────────────────────────╯
```

*"A quiet desktop for a loud mind."*

<br>

![Arch](https://img.shields.io/badge/Arch_Linux-1793D1?style=for-the-badge&logo=archlinux&logoColor=white)
![Hyprland](https://img.shields.io/badge/Hyprland-58E1FF?style=for-the-badge&logo=hyprland&logoColor=black)
![Wayland](https://img.shields.io/badge/Wayland-0d1117?style=for-the-badge&logo=wayland&logoColor=white)
![Theme](https://img.shields.io/badge/theme-Midnight_Ice-6e40c9?style=for-the-badge)

</div>

---

## ◈ Overview

Personal dotfiles for my **Hyprland** setup on **Arch Linux**.
Every component (bar, launcher, lock screen, terminal, shell) follows a single
visual language: **Midnight Ice**. Deep dark surfaces, cold accents, no noise.

> Built to stay out of the way. Present when needed, invisible otherwise.

<!-- TODO: add a screenshot -->
<!-- ![Desktop](./assets/screenshot.png) -->

---

## ◈ Components

| Symbol | Role | Program | Directory |
|:---:|---|---|---|
| ⬢ | Compositor | **Hyprland** + Hyprlock | [`hyprland-dotfiles/`](./hyprland-dotfiles) |
| ▬ | Status bar | **Waybar** | [`waybar/`](./waybar) |
| ⌕ | Launcher | **Wofi** | [`wofi/`](./wofi) |
| ⏻ | Power menu | **Wlogout** | [`wlogout/`](./wlogout) |
| ▣ | Terminal | **Kitty** | [`kitty/`](./kitty) |
| $ | Shell | **Bash** | [`bash/`](./bash) |
| ≡ | File listing | **Eza** | [`eza/`](./eza) |
| ◉ | System info | **Fastfetch** | [`fastfetch/`](./fastfetch) |
| ▲ | Resource monitor | **Btop** | [`btop/`](./btop) |
| ✎ | Editors | **Neovim** · **Vim** | [`nvim/`](./nvim) · [`vim/`](./vim) |
| ⟲ | Legacy config | Hyprland 0.56 (hyprlang) | [`backup/`](./backup) |

---

## ◈ Architecture

```mermaid
graph TD
    A[("Arch Linux")] --> H["⬢ Hyprland"]

    H --> W["▬ Waybar"]
    H --> R["⌕ Wofi"]
    H --> O["⏻ Wlogout"]
    H --> L["🔒 Hyprlock"]
    H --> K["▣ Kitty"]

    K --> B["$ Bash"]
    B --> E["≡ Eza"]
    B --> F["◉ Fastfetch"]
    B --> T["▲ Btop"]
    B --> N["✎ Neovim / Vim"]

    MI{{"❄ Midnight Ice"}} -.-> W
    MI -.-> R
    MI -.-> O
    MI -.-> L
    MI -.-> K
    MI -.-> E
```

---

## ◈ Palette

| Swatch | Role | Hex |
|:---:|---|---|
| ![](https://img.shields.io/badge/-%20-0b0f14?style=flat-square) | Background | `#0b0f14` <!-- TODO --> |
| ![](https://img.shields.io/badge/-%20-1a2230?style=flat-square) | Surface | `#1a2230` <!-- TODO --> |
| ![](https://img.shields.io/badge/-%20-7fdbff?style=flat-square) | Accent | `#7fdbff` <!-- TODO --> |
| ![](https://img.shields.io/badge/-%20-c9d6e3?style=flat-square) | Foreground | `#c9d6e3` <!-- TODO --> |

---

## ◈ Repository Layout

```
Hyprland/
│
├── hyprland-dotfiles/   ⬢  hyprland, hyprlock
├── waybar/              ▬  status bar
├── wofi/                ⌕  launcher
├── wlogout/             ⏻  power menu
├── kitty/               ▣  terminal
├── bash/                $  shell config
├── eza/                 ≡  ls replacement theme
├── fastfetch/           ◉  system info
├── btop/                ▲  resource monitor
├── nvim/                ✎  neovim
├── vim/                 ✎  vim
│
├── backup/
│   └── hypr-0.56-hyprlang/   ⟲  legacy configuration
│
└── README.md
```

---

## ◈ Installation

> ⚠ **Back up your existing configuration first.**
> These files will replace what you currently have.

### 1 · Dependencies

```bash
sudo pacman -S hyprland hyprlock waybar wofi kitty \
               neovim vim btop fastfetch eza
# wlogout: install from the official repos or the AUR, depending on availability
```

### 2 · Clone

```bash
git clone https://github.com/d1g1talPr1nce/Hyprland.git ~/dotfiles
cd ~/dotfiles
```

### 3 · Back up and link

```bash
mkdir -p ~/.config-backup

for dir in waybar wofi wlogout kitty btop fastfetch eza nvim; do
    [ -e ~/.config/$dir ] && mv ~/.config/$dir ~/.config-backup/
    ln -s ~/dotfiles/$dir ~/.config/$dir
done

# Hyprland
[ -e ~/.config/hypr ] && mv ~/.config/hypr ~/.config-backup/
ln -s ~/dotfiles/hyprland-dotfiles ~/.config/hypr   # TODO: verify path
```

<sub>Symlinks keep the repository as the single source of truth:
edit once, the change is live everywhere.</sub>

### 4 · Reload

```bash
hyprctl reload
```

---

## ◈ Keybindings

| Keys | Action |
|---|---|
| `SUPER` + `Return` | Terminal <!-- TODO --> |
| `SUPER` + `D` | Launcher <!-- TODO --> |
| `SUPER` + `L` | Lock screen <!-- TODO --> |
| `SUPER` + `Escape` | Power menu <!-- TODO --> |

---

<div align="center">

```
·  ·  ·   ❄   ·  ·  ·
```

<sub>Crafted by <b>d1g1talPr1nce</b> &nbsp;·&nbsp; Arch Linux &nbsp;·&nbsp; 2026</sub>

<sub><i>Order is not the absence of complexity. It is complexity, understood.</i></sub>

</div>
