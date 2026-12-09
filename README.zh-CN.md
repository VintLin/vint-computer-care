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

一组面向本机电脑管理、诊断、清理、跨系统路径处理与安全自动化的可复用 Agent Skills，覆盖 macOS、Windows 与 Linux。

## 核心能力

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

## 快速开始

安装完整技能集，或按需安装单个技能：

```bash
npx skills add VintLin/vint-computer-care
```

```bash
npx skills add VintLin/vint-computer-care --list
npx skills add VintLin/vint-computer-care --skill computer-health
```

## 架构与边界

- **先只读诊断，再做最小可回滚变更**：所有技能默认先收集只读基线，再给出可执行建议。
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
