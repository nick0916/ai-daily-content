---
id: inbox_93f67cd9
date: 2027-01-02
source_ref: "[[00-inbox/2027-01-02/0328-github-trending-agent-tools-t8y2-motty-6-990-124-6817]]"
title: "t8y2/motty ⭐ 6,990(今日 +124)"
url: https://github.com/t8y2/motty
source: github-trending-agent-tools
published_at: 2027-01-02T03:28:04.926210+00:00
fetched_at: 2027-01-02T03:36:20.745765+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Motty 是把 SSH、SFTP、連接埠轉發、VNC/RDP、AI 助理與 MCP 整合在單一視窗的 Go 桌面 SSH 客戶端。 **Why** 原文指出，工作階段不必為檔案或遠端畫面另開 app 或瀏覽器分頁。 **How** 以 Go 開發、不使用 webview；密碼存於 AES-256-GCM 加密的保險庫，金鑰放在系統密鑰儲存區。 **What** 支援 Mosh 與跳板鏈轉發，也提供 Docker 瀏覽器版（埠 8090）；原文標示為 GitHub 專案，星數 6,990（今日 +124），並表示不含分析工具。"
key_points:
  - "單一視窗整合終端機、SFTP、連接埠轉發、VNC/RDP、AI 助理與 MCP"
  - "密碼存於 AES-256-GCM 保險庫，金鑰存於系統密鑰儲存區"
  - "提供 Docker 瀏覽器版（埠 8090），並支援 Mosh 於 Wi-Fi 或 VPN 切換時保持工作階段"
tags: [ssh, sftp, go, mcp, desktop-app, open-source]
topics: [agents.mcp, product_and_org.product]
importance: 2
novelty: 2
insight_quality: 2
insight_type: tool
deep_dive_candidate: false
deep_dive_approved: false
---

## t8y2/motty ⭐ 6,990(今日 +124)

Motty 是把 SSH、SFTP、連接埠轉發、VNC/RDP、AI 助理與 MCP 整合在單一視窗的 Go 桌面 SSH 客戶端。

**Why** 原文指出，工作階段不必為檔案或遠端畫面另開 app 或瀏覽器分頁。

**How** 以 Go 開發、不使用 webview；密碼存於 AES-256-GCM 加密的保險庫，金鑰放在系統密鑰儲存區。

**What** 支援 Mosh 與跳板鏈轉發，也提供 Docker 瀏覽器版（埠 8090）；原文標示為 GitHub 專案，星數 6,990（今日 +124），並表示不含分析工具。

### 重點
- 單一視窗整合終端機、SFTP、連接埠轉發、VNC/RDP、AI 助理與 MCP
- 密碼存於 AES-256-GCM 保險庫，金鑰存於系統密鑰儲存區
- 提供 Docker 瀏覽器版（埠 8090），並支援 Mosh 於 Wi-Fi 或 VPN 切換時保持工作階段

**原文：** [github-trending-agent-tools](https://github.com/t8y2/motty)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

SSH, SFTP, port forwarding, VNC/RDP, AI assistant and MCP in one native window — Go desktop app on Viva, no webview. Also runs in a browser via Docker.

Sponsors

Screenshots

Why Motty?

Install

Quick start

Features

Build from source

Security

Architecture

Troubleshooting

Community

Contributing

Contributors

License

Acknowledgements

Docker

Package managers

The terminal

Hosts and authentication

Files

Forwarding and jump chains

Remote desktops

Assistant and MCP

Backup and sync

Development builds

English | 简体中文 | 日本語 | Русский

 

 

 

A real session: the file panel, a shell following a deploy log, and the assistant reading the same terminal.

Motty is a desktop SSH client. The terminal, the SFTP panel, port forwards,
remote desktops and an AI assistant share one window, so a session does not
need a second app for files or a browser tab for a screen. A browser build also
runs from a Docker image, for a NAS, a headless server or any machine where you
would rather not install a desktop app.

The full documentation lives at https://motty.page/en/docs ; this file covers
the project, the packages and how to build it.

Hosts stay organised. Groups, tags, colours and icons, importable from
 OpenSSH config, PuTTY, MobaXterm and twelve more. Passwords go to an
 AES-256-GCM vault; the key lives in the system secret store.

A session you can watch. Split the pane, then read the host's
 CPU, memory, disk and network beside the shell that is using them.

Screens too, when you need them. VNC and RDP connect, and both can
 ride an SSH host when the server only listens on its own loopback.

Tunnels you can see. Local, remote, SOCKS5, HTTP CONNECT and
 remote SOCKS5 rules bind to loopback by default (a listen address is a per-device choice),
 are saved, and start when you say so. A tunnel
 stops with the SSH tab that owns it.

Keyboard first. Tabs, splits, SFTP, forwarding and the assistant are
commands in the palette; the mouse is optional. Mosh when the network
moves: an SSH host can carry its terminal over Mosh, keeping the session
through Wi-Fi, hotspot and VPN changes and drawing slow-link typing before the
echo; docs/mosh.md lists what such a session does not carry. Honest about limits: docs/remote-desktop.md lists what the VNC and RDP
implementations do not do, and the release notes say which platforms were
tested on real hardware. No analytics. By default, the desktop app checks dl.motty.page for updates. You can turn off Check automatically under Settings > About .

Download the package for your platform from the releases page :

Standard Windows packages require Windows 8 or Windows Server 2012 or later.
The local terminal needs Windows 10 version 1809 or later. When a release
includes an amd64-win7.zip , it supports remote SSH on Windows 7 SP1 x64
with Platform Update KB2670838. Update that portable build from the release page.

macOS builds are signed and notarized when the release has the credentials.
Windows builds are signed when a certificate is configured. Linux packages are
not signed. AUR is not available yet.

The browser build runs in a container and serves the page itself on port 8090,
which suits a NAS, a headless server or a machine where you would rather not
install a desktop app. Images are published for linux/amd64 and linux/arm64 as t8y2/motty-web on Docker Hub and ghcr.io/t8y2/motty on GitHub Container
Registry.

Open http://localhost:8090 , sign in, and use the workbench in the browser.
Everything the container saves lives in the /data volume. Put TLS in front of
it and set MOTTY_SECURE_COOKIES=1 before exposing it. See Docker for a Docker Compose example,
options and limitations.

With Docker Compose, write the password in mapping form; the quotes in the
list form - MOTTY_PASSWORD='change-me' are part of the value. A
host directory mounted at /data must be owned by uid 1000
( chown -R 1000:1000 ), which is the user the image runs as.

The cask installs the notarized disk image and is marked as self-updating, so an
installed copy updates itself. A manually unpacked Windows portable ZIP can
update itself when a signed release is available; it keeps motty-data intact.
Older portable builds need one manual ZIP replacement before this is available.
Scoop installs the portable copy but manages its version directories: its motty-data folder is persisted across versions and scoop update motty is how
it updates.

The command palette is Command+Shift+P on macOS and Control+Shift+P elsewhere. Default shortcuts use Command on macOS and Control on Windows/Linux;
all of them are configurable.

On Windows, choose the local shell from the dropdown in Settings → Terminal
→ Local shell , below Inline suggestions . Motty detects installed shells
such as PowerShell, CMD and Git Bash from PATH and common installation folders,
and lists each installed WSL distribution as its own entry. A tab or side-bar
row shows the shell's own mark, and a distribution shows its logo. The file
panel opens inside a WSL terminal's distribution, through the distribution's \\wsl.localhost share, and follows the folder the shell reports; the resource
monitor samples the distribution itself. Choose the distribution here, rather
than typing wsl into PowerShell: only a shell Motty starts itself can report
its folder. The choice stays on this computer and applies to new or reconnected
local terminals.

From a shell or file manager, run motty --dir "my project" to open a local
terminal in that folder. Relative paths start in the caller's working directory.
Use motty --local-shell=powershell --dir "my project" to pick a shell.
If the directory is omitted or no longer exists, Motty uses the usual starting
folder. If a regular Motty instance is already running, it opens the terminal
in a new window. Add --reuse-window to open a tab in the most recently
opened Motty window and bring it forward, for example motty --reuse-window --dir "my project" . With no running copy, this opens
the first window as usual. Add --command "adb devices" to type that line into
the new shell once it is ready; the shell stays open afterw

</details>