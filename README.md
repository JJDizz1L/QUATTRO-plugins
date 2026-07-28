# QUATTRO-plugins

A collection of bar plugins for **Omarchy 4 (QUATTRO)** — Arch Linux + Hyprland. Feel free to fork for other QuickShell environments.

Each plugin lives in its own repository so you can install only what you need.

## Plugins

| Plugin | Description |
|--------|-------------|
| [dizziee.cline-model-usage](https://github.com/JJDizz1L/dizziee.cline-model-usage) | Cline token usage at a glance — today, this week, and all-time per model |
| [dizziee.opencode-model-usage](https://github.com/JJDizz1L/dizziee.opencode-model-usage) | OpenCode token usage at a glance — today, this week, and all-time per model |
| [dizziee.power-profiles](https://github.com/JJDizz1L/dizziee.power-profiles) | One-click switching between power-saver, balanced, and performance profiles |
| [dizziee.system-stats](https://github.com/JJDizz1L/dizziee.system-stats) | CPU, GPU, memory, and storage monitor with per-compartment toggles |
| [dizziee.system-updates](https://github.com/JJDizz1L/dizziee.system-updates) | Available updates for pacman, AUR, and Flatpak with per-repo update buttons |

## Installation

Install any plugin with a single command:

```sh
omarchy plugin add https://github.com/JJDizz1L/<plugin-repo>.git --enable
```

Then place it in your bar layout with `omarchy bar plugin add <plugin-id> --section <left|center|right>`.

Every repo includes a README with suggested placement, configuration options, a preview screenshot, and uninstall instructions.

## License

All plugins are released under the [MIT License](LICENSE).
