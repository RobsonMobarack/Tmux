# 💻 Terminal Workspace: Tmux Configuration

A refined, keyboard-centric Tmux environment built for maximum efficiency. This configuration prioritizes a seamless terminal-based development workflow, featuring intuitive Vim-like navigation, a polished interface, and native integration with Neovim.

## ✨ Key Features

* **Seamless Neovim Integration:** Move fluidly between Tmux panes and Neovim splits using standard `hjkl` keys without losing focus, allowing you to maintain speed without touching the mouse.
* **Aesthetic & Informative Status Bar:** Powered by [Catppuccin (Mocha)](https://github.com/catppuccin/tmux) with a rounded style, positioned at the top for better visibility. Includes modules for CPU usage, session info, uptime, and time.
* **Ergonomic Window Management:** 1-based indexing for windows and panes (matches the keyboard number row intuitively), with automatic renumbering when a window is closed.
* **Synchronized Panes:** Quickly toggle pane synchronization to send the same command to multiple panes simultaneously.
* **Frictionless Reloads:** Reload the configuration on the fly with a single keystroke.

## 📦 Prerequisites

Before installing, ensure you have the following dependencies met:

* **Tmux** (version 3.0+)
* **Git**
* [**TPM (Tmux Plugin Manager)**](https://github.com/tmux-plugins/tpm)
* A **Nerd Font** (Optional, but highly recommended for Catppuccin icons)

## 🚀 Installation

1.  **Install TPM** (if you haven't already):
    ```bash
    git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
    ```

2.  **Back up your existing configuration** (optional):
    ```bash
    mv ~/.tmux.conf ~/.tmux.conf.bak
    ```

3.  **Copy this configuration**:
    Download or copy the `tmux.conf` file to your home directory:
    ```bash
    cp tmux.conf ~/.tmux.conf
    ```

4.  **Install Plugins**:
    Open Tmux and hit `Prefix + I` (capital I) to fetch and install the plugins via TPM.

## ⌨️ Custom Keybindings

> **Note:** The default prefix key is `Ctrl + b` unless you have explicitly mapped it elsewhere.

| Action | Keybinding | Command/Details |
| :--- | :--- | :--- |
| **Reload Config** | `Prefix + r` | Sources `~/.tmux.conf` without restarting the server. |
| **Sync Panes** | `Prefix + a` | Toggles input synchronization across all active panes. |
| **Select Pane Left** | `Prefix + h` | Moves focus to the left pane. |
| **Select Pane Down** | `Prefix + j` | Moves focus to the bottom pane. |
| **Select Pane Up** | `Prefix + k` | Moves focus to the top pane. |
| **Select Pane Right**| `Prefix + l` | Moves focus to the right pane. |

### Vim-Tmux-Navigator (Smart Splits)
Thanks to `vim-tmux-navigator`, if you are inside a Neovim session, you can use `Ctrl + h/j/k/l` to seamlessly jump between Neovim splits and Tmux panes.

## 🔌 Plugins Used

* [`tpm`](https://github.com/tmux-plugins/tpm) - The plugin manager.
* [`catppuccin/tmux`](https://github.com/catppuccin/tmux) - Soothing pastel theme (Mocha flavor).
* [`tmux-cpu`](https://github.com/tmux-plugins/tmux-cpu) - Enables CPU metrics in the status line.
* [`vim-tmux-navigator`](https://github.com/christoomey/vim-tmux-navigator) - Seamless navigation between tmux panes and vim splits.

---
*Maintained for a high-performance terminal workflow.*
