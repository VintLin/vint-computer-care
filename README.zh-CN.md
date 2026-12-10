<p align="right">
  <a href="./README.md">English</a> · <strong>简体中文</strong> · <a href="./README.ja.md">日本語</a>
</p>

<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="vint-computer-care：面向本机诊断、清理、路径转换与安全自动化的 9 个 Agent Skills">
</p>

<p align="center">
  <a href="./skills"><img src="https://img.shields.io/badge/Agent_Skills-9_modules-2563EB?style=flat-square" alt="9 个 Agent Skills"></a>
  <img src="https://img.shields.io/badge/platform-macOS_%7C_Windows_%7C_Linux-16A34A?style=flat-square" alt="支持 macOS Windows Linux">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-0F172A?style=flat-square" alt="MIT 开源协议"></a>
</p>

为你的 AI Agent 提供一套“先只读诊断、再安全执行”的本机维护工具箱，覆盖 macOS、Windows 与 Linux 的卡顿排查、空间回收、网络与权限修复及本地自动化。

## 效果预览

**示例 1 — 可复现性能体检报告（`computer-health`）：**

```text
Baseline:
- Symptom: 本地 Docker + TypeScript 构建期间风扇起飞、界面卡顿
- Workload: macOS arm64，16 GB 内存，48 GB 可用磁盘，`npm run build`
- Key metrics: Memory Pressure 黄色，Swap 已用 6.4 GB（持续增长），Docker VM 占用 7.2 GB RSS

Diagnosis:
- Main bottleneck: Docker Desktop 内存上限偏高叠加并发构建，引发内存/Swap 压力
- Evidence: 构建期间 pageouts 持续攀升，但 CPU 空闲仍大于 30%
- Non-bottlenecks: 磁盘剩余空间充足，未触发温控降频
- Confidence: High

Action:
- Smallest recommended change: 将 Docker Desktop 内存上限调至 4 GB，并限制构建并发 `--concurrency=2`
- Risk: 低（可在 Docker 设置中随时还原）
- Rollback or undo: 将 Docker Desktop 内存滑块恢复为原值
- Re-test command: 运行 `/usr/bin/time -l npm run build` 并同步观察 `memory_pressure`
```

**示例 2 — 风险分级清理候选清单（`storage-clean`）：**

```text
Path: ~/Library/Caches/Homebrew
Size: 4.8 GB
Category: Low（可重新下载的包管理器缓存）
Risk: Low
Why it is probably safe/risky: 仅包含已下载的安装包归档，不影响当前已安装的软件。
Cleanup command: brew cleanup --prune=all
Rollback/re-download cost: 后续重装时自动重新下载（约 2 分钟）
Needs admin: No
Requires explicit confirmation: Yes
```

## 核心功能

- **基于证据的性能体检**：通过内存压力、Swap/Pagefile 增长、CPU 负载、磁盘 I/O、温控与容器限额定位真实瓶颈，而不是只看“剩余内存百分比”盲猜。
- **风险分级的安全空间回收**：严格区分可重建缓存与用户文件、Docker Volume、WSL 发行版等高风险资产，删除前逐项确认并做前后空间复测。
- **网络与 macOS 权限排查修复**：覆盖 DNS、MTU、Wi-Fi/有线与 VPN/代理路由冲突排查，以及 macOS TCC、完全磁盘访问权限与重签名漂移修复。
- **跨系统路径与工作站维护**：无缝规范化 Windows UNC、macOS `smb://` 与 `/Volumes` 共享路径，调优长插电 macOS 工作站稳定性，并维护本地 `.codex` 日志与元数据一致性。
- **可控的本地监控与自动化**：支持长耗时任务的心跳保活监控（`processes-monitor`）与目录变更自动触发命令、重启或备份（`folder-watch`）。

## 快速开始

安装完整技能集，或按需安装单个技能：

```bash
npx skills add VintLin/vint-computer-care
```

```bash
npx skills add VintLin/vint-computer-care --list
npx skills add VintLin/vint-computer-care --skill computer-health
```

可直接复制给编程 Agent 的常用提示词：

```text
# 1. 排查电脑变慢的真实原因（先只读采集基线）
使用 computer-health 采集本机只读基线，判断当前瓶颈是内存、CPU、磁盘 I/O 还是 Docker。

# 2. 安全盘点可回收磁盘空间（先不删除）
使用 storage-clean 测量体积最大的缓存与下载目录，按风险分级列出清理方案，等我确认后再执行。

# 3. 排查网络延迟抖动或 VPN 分流 DNS 异常
使用 network-optimize 采集当前 DNS、MTU 与路由快照，定位丢包或解析变慢的根因。
```

## 架构与文档

全部 9 个技能按场景组织在 [`skills/`](./skills) 下，内置分平台参考文档（`macos.md`、`windows.md`、`linux.md`）与只读采集脚本：

| 分类 | Skill | 职责范围 |
| :--- | :--- | :--- |
| **诊断与修复** | [`computer-health`](./skills/computer-health/SKILL.md) | CPU、内存、Swap、磁盘 I/O、温控与容器资源压力的可复现体检报告 |
| **诊断与修复** | [`network-optimize`](./skills/network-optimize/SKILL.md) | 延迟、丢包、DNS、MTU、Wi-Fi/有线与 VPN/代理路由冲突排查 |
| **诊断与修复** | [`permissions-fix`](./skills/permissions-fix/SKILL.md) | macOS TCC、完全磁盘访问权限、沙盒与重签名后的权限漂移修复 |
| **清理与维护** | [`storage-clean`](./skills/storage-clean/SKILL.md) | 缓存、下载目录、Docker/WSL 膨胀与系统日志的安全空间回收 |
| **清理与维护** | [`path-convert`](./skills/path-convert/SKILL.md) | Windows UNC、macOS `smb://` 与 `/Volumes` 挂载路径互转与规范化 |
| **清理与维护** | [`desktop-tune`](./skills/desktop-tune/SKILL.md) | macOS 长插电工作站稳定性、睡眠唤醒、USB/音频掉线与充电上限调优 |
| **监控与自动化** | [`processes-monitor`](./skills/processes-monitor/SKILL.md) | 长耗时任务、构建、脚本与服务的心跳保活监控与异常捕获 |
| **监控与自动化** | [`folder-watch`](./skills/folder-watch/SKILL.md) | 基于目录文件变更触发命令、服务重启、备份或通知 |
| **自维护** | [`codex-optimize`](./skills/codex-optimize/SKILL.md) | 本地 `.codex` 会话/日志/Worktree 清理及 SQLite/JSONL 元数据一致性同步 |

- **先只读诊断，再做最小可回滚变更**：所有技能默认先收集只读基线，再给出最小化的可执行建议。
- **高风险操作显式门禁**：涉及删除文件、修改系统配置、终止进程、调整网络规则或注册常驻自动化前，必须先说明范围、风险、回滚方案与验证步骤。
- 详细版本记录与各技能参考脚本见 [`CHANGELOG.md`](./CHANGELOG.md) 与 [`skills/`](./skills)。

## Star History

<a href="https://www.star-history.com/#VintLin/vint-computer-care&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=VintLin/vint-computer-care&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=VintLin/vint-computer-care&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=VintLin/vint-computer-care&type=Date" />
 </picture>
</a>

## 开源协议

[MIT](./LICENSE)
