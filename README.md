# Ilai

**A fast agent IDE.** Run coding agents on your Linux servers over SSH, watch them all from one window,
answer them when they ask, review what they changed and ship it.

| | Download | |
|---|---|---|
| **Windows** | **[Ilai-Setup.exe](https://github.com/infiotinc/Ilai/releases/latest/download/Ilai-Setup.exe)** | Windows 10 (1809 or newer) or 11, 64-bit |
| **macOS** | **`ilai-<version>-macos-arm64.zip`** in [the latest release](https://github.com/infiotinc/Ilai/releases/latest) | Apple Silicon, macOS 14 or newer |
| **Linux** | **`ilai-<version>-linux-x86_64.tar.gz`** or the `.deb` in [the latest release](https://github.com/infiotinc/Ilai/releases/latest) | x86_64, glibc 2.28 or newer |
| **Handbook** | **[Ilai-Handbook.pdf](https://github.com/infiotinc/Ilai/releases/latest/download/Ilai-Handbook.pdf)** | Every feature, step by step |

Ilai looks for updates by itself and tells you when one is out. [All releases](https://github.com/infiotinc/Ilai/releases)

## What it does

- **Agents, all in view.** Pi runs in terminals on your server, inside Ilai's own terminal host (ilai-term), so they
  keep working when you close the laptop or the network drops. The sidebar and
  the dashboard (`Ctrl Shift D`) show which one is working, which is done and which needs you; answer it right there.
- **Review, then ship.** The Changes tab shows what an agent changed, file by file. Comment on a line and send the
  comments back to the agent. Restore points let you undo an agent's whole run.
- **GitHub and Jira built in.** Your branch's pull request with its checks and reviews, every open pull request with
  how it stands, and your Jira issues. Start an agent on an issue or on failing checks in one click.
- **A real editor and terminals.** Syntax colours, search across files, Git, a file explorer, split columns, and
  terminals with your shell. Attach images and files to an agent from your PC.
- **A browser for agents.** On Windows, a browser inside Ilai that agents on the server drive: they test pages
  with it, and hand sign-ins to you.
- **Yours to reshape.** `~/.config/ilai/ui.json` adds buttons, shapes the sidebar, gives you a slim second sidebar
  (docks), a floating overlay and extension pages in place of pieces, and scales text, spacing and corners — applied
  live. Extensions fill 25 slots, 11 panel regions and 15 replace tokens, add hooks, mentions, pickers, annotations
  and settings fields, and each version can be restored.
- **Fast.** Native and drawn on the GPU: no Electron, no webview. One small program that opens in a blink and uses no
  CPU when idle. 37 themes.

## Screenshots

| Chat | The sidebar: devices, chats, worktrees and terminals |
|---|---|
| ![A Chat with the agent working, tool calls and edited files](screenshots/01-chat.png) | ![The sidebar with This device, chats, worktrees and terminals](screenshots/02-sidebar.png) |

| Changes | GitHub |
|---|---|
| ![The Changes tab showing a Git diff](screenshots/03-changes.png) | ![A GitHub pull request with conversation and checks](screenshots/04-github.png) |

![Settings: General, with the sections down the side](screenshots/05-settings.png)

## Safe by design

- Everything between your PC and your server goes over **SSH**. Nothing listens on the network.
- Passwords and keys are kept in Windows' own credential vault. GitHub and Jira sign-ins stay on the server; Ilai on
  your PC never holds their tokens.
- Updates are checked against the release's published digest before they install.
- **One update for your servers too.** What Ilai puts on a server — its agent with pi, the Node.js it runs on, and
  ilai-term — is the set that Ilai release was tested with, each file checked against its SHA-256 where it lands.
  Nothing is installed from npm there, and plain SSH hosts are left untouched.

## Install

1. Download **[Ilai-Setup.exe](https://github.com/infiotinc/Ilai/releases/latest/download/Ilai-Setup.exe)**
   and double-click it.
2. Windows may say *Windows protected your PC*, because the installer is not signed yet. Click **More info**, then
   **Run anyway**.
3. Start Ilai from the Start menu. Click the host button at the top left, then **New SSH Connection…**, to reach your
   server. Ilai sets up what it needs there by itself.

To uninstall: **Settings → Apps → Ilai → Uninstall**.

The [handbook](https://github.com/infiotinc/Ilai/releases/latest/download/Ilai-Handbook.pdf) covers
every feature step by step, with all the keyboard shortcuts.

## Feedback

Found a bug or want something? [Open an issue](https://github.com/infiotinc/Ilai/issues).
