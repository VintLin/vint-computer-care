<p align="right">
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.ja.md">日本語</a>
</p>

<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="vint-computer-care: 9 Agent Skills for local machine diagnostics, cleanup, path conversion, and safe automation">
</p>

<p align="center">
  <a href="./skills"><img src="https://img.shields.io/badge/Agent_Skills-9_modules-2563EB?style=flat-square" alt="9 Agent Skills"></a>
  <img src="https://img.shields.io/badge/platform-macOS_%7C_Windows_%7C_Linux-16A34A?style=flat-square" alt="macOS Windows Linux">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-0F172A?style=flat-square" alt="MIT License"></a>
</p>

Reusable Agent Skills for local computer maintenance, diagnostics, cleanup, cross-OS path handling, and safe automation across macOS, Windows, and Linux.

## Overview

| Category | Skill | Responsibility |
| :--- | :--- | :--- |
| **Diagnostics** | [`computer-health`](./skills/computer-health/SKILL.md) | Reproducible health checks for CPU, memory, swap, disk I/O, thermals, and container pressure |
| **Diagnostics** | [`network-optimize`](./skills/network-optimize/SKILL.md) | Latency, packet loss, DNS, MTU, Wi-Fi/Ethernet, and VPN/proxy routing diagnostics |
| **Diagnostics** | [`permissions-fix`](./skills/permissions-fix/SKILL.md) | macOS TCC, Full Disk Access, sandbox, and binary re-signing permission recovery |
| **Cleanup** | [`storage-clean`](./skills/storage-clean/SKILL.md) | Safe disk reclamation for caches, Downloads, Docker/WSL bloat, and OS logs |
| **Cleanup** | [`path-convert`](./skills/path-convert/SKILL.md) | Convert and normalize Windows UNC, macOS `smb://`, and `/Volumes` share paths |
| **Cleanup** | [`desktop-tune`](./skills/desktop-tune/SKILL.md) | Plugged-in macOS workstation stability, sleep/wake, USB/audio dropouts, and charge limits |
| **Automation** | [`processes-monitor`](./skills/processes-monitor/SKILL.md) | Heartbeat liveness monitoring for long-running local jobs, builds, and services |
| **Automation** | [`folder-watch`](./skills/folder-watch/SKILL.md) | File-change automation for commands, restarts, backups, and notifications |
| **Maintenance** | [`codex-optimize`](./skills/codex-optimize/SKILL.md) | Local `.codex` session/log/worktree cleanup and SQLite/JSONL metadata consistency |

## Quick Start

Install the full suite or pick an individual skill:

```bash
npx skills add VintLin/vint-computer-care
```

```bash
npx skills add VintLin/vint-computer-care --list
npx skills add VintLin/vint-computer-care --skill computer-health
```

## Architecture & Boundaries

- **Diagnose before mutating**: every skill starts with read-only inspection and prefers minimal, reversible changes.
- **Explicit risk gate**: deleting files, changing system settings, terminating processes, editing network rules, or adding persistent jobs requires stating scope, risk, rollback, and verification first.
- See [`CHANGELOG.md`](./CHANGELOG.md) and [`skills/`](./skills) for per-skill references and scripts.

## Star History

<a href="https://www.star-history.com/#VintLin/vint-computer-care&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=VintLin/vint-computer-care&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=VintLin/vint-computer-care&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=VintLin/vint-computer-care&type=Date" />
 </picture>
</a>

## License

[MIT](./LICENSE)
