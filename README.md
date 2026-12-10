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

Give your AI agent a read-only-first toolkit for diagnosing slow machines, reclaiming disk space safely, untangling network or macOS permission issues, and automating local maintenance across macOS, Windows, and Linux.

## Showcase

**Example 1 — Reproducible Health Report (`computer-health`):**

```text
Baseline:
- Symptom: Fan spin-up and UI lag during local Docker + TypeScript builds
- Workload: macOS arm64, 16 GB RAM, 48 GB free disk, `npm run build`
- Key metrics: Memory Pressure yellow, Swap Used 6.4 GB (growing), Docker VM 7.2 GB RSS

Diagnosis:
- Main bottleneck: Memory/swap pressure driven by Docker Desktop VM ceiling + parallel build workers
- Evidence: Pageouts climbing during build; CPU idle still >30%
- Non-bottlenecks: Disk free space healthy; no thermal throttling detected
- Confidence: High

Action:
- Smallest recommended change: Cap Docker Desktop memory to 4 GB and run build with `--concurrency=2`
- Risk: Low (reversible in Docker settings)
- Rollback or undo: Restore Docker Desktop memory slider to previous value
- Re-test command: `/usr/bin/time -l npm run build` while watching `memory_pressure`
```

**Example 2 — Risk-Gated Cleanup Candidate (`storage-clean`):**

```text
Path: ~/Library/Caches/Homebrew
Size: 4.8 GB
Category: Low (re-downloadable package manager cache)
Risk: Low
Why it is probably safe/risky: Contains downloaded bottle archives only; installed formulas remain intact.
Cleanup command: brew cleanup --prune=all
Rollback/re-download cost: Packages re-download on next reinstall (~2 min)
Needs admin: No
Requires explicit confirmation: Yes
```

## Features

- **Evidence-First Performance Triage**: Pinpoints real CPU, memory pressure/swap, disk I/O, thermal, or VM/container bottlenecks with reproducible reports instead of guessing from "free RAM" percentages.
- **Risk-Tiered Disk Reclamation**: Separates re-downloadable caches from high-risk user files, Docker volumes, and WSL distros—requiring explicit confirmation and before/after free-space verification.
- **Network & macOS Permission Recovery**: Diagnoses DNS, MTU, Wi-Fi/Ethernet, and VPN/proxy routing conflicts, plus macOS TCC / Full Disk Access drift after app updates or re-signing.
- **Cross-OS Path & Workstation Hygiene**: Converts Windows UNC, macOS `smb://`, and `/Volumes` share paths cleanly, tunes plugged-in macOS workstations, and keeps local `.codex` logs and metadata consistent.
- **Safe Local Automation**: Monitors long-running jobs with heartbeat liveness checks (`processes-monitor`) and triggers commands, restarts, or backups on folder changes (`folder-watch`).

## Quick Start

Install the full suite or pick an individual skill:

```bash
npx skills add VintLin/vint-computer-care
```

```bash
npx skills add VintLin/vint-computer-care --list
npx skills add VintLin/vint-computer-care --skill computer-health
```

Copyable prompts to run in your coding agent:

```text
# 1. Diagnose why a machine feels slow (read-only first)
Use computer-health to collect a read-only baseline and tell me whether memory, CPU, disk I/O, or Docker is the bottleneck.

# 2. Audit reclaimable disk space before deleting anything
Use storage-clean to measure my largest caches and Downloads, group candidates by risk, and wait for my approval before cleaning.

# 3. Troubleshoot flaky latency or VPN split-DNS issues
Use network-optimize to snapshot DNS, MTU, and routing state and pinpoint what is causing packet loss or slow lookups.
```

## Architecture & Docs

All 9 skills live under [`skills/`](./skills) with per-platform references (`macos.md`, `windows.md`, `linux.md`) and read-only diagnostic helper scripts:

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

- **Diagnose before mutating**: Every skill begins with read-only inspection and recommends the smallest reversible change.
- **Explicit risk gate**: Deleting files, changing system settings, killing processes, editing network rules, or adding persistent jobs requires stating scope, risk, rollback, and verification steps first.
- See [`CHANGELOG.md`](./CHANGELOG.md) for release history and [`skills/`](./skills) for platform references and helper scripts.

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
