<p align="right">
  <a href="./README.md">English</a> · <a href="./README.zh-CN.md">简体中文</a> · <strong>日本語</strong>
</p>

<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="vint-computer-care：ローカル PC の診断・クリーンアップ・パス変換・安全な自動化のための 9 つの Agent Skills">
</p>

<p align="center">
  <a href="./skills"><img src="https://img.shields.io/badge/Agent_Skills-9_modules-2563EB?style=flat-square" alt="9 Agent Skills"></a>
  <img src="https://img.shields.io/badge/platform-macOS_%7C_Windows_%7C_Linux-16A34A?style=flat-square" alt="macOS Windows Linux">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-0F172A?style=flat-square" alt="MIT License"></a>
</p>

macOS・Windows・Linux 向けのローカル PC 診断、ストレージ整理、パス変換、ワークステーション調整、安全な自動化をまとめた再利用可能な Agent Skills 集です。

## 主な機能

| カテゴリ | Skill | 役割 |
| :--- | :--- | :--- |
| **診断・修復** | [`computer-health`](./skills/computer-health/SKILL.md) | CPU・メモリ・Swap・ディスク I/O・温度・コンテナ負荷の再現可能な診断レポート |
| **診断・修復** | [`network-optimize`](./skills/network-optimize/SKILL.md) | 遅延・パケットロス・DNS・MTU・VPN/プロキシ競合の調査 |
| **診断・修復** | [`permissions-fix`](./skills/permissions-fix/SKILL.md) | macOS TCC・フルディスクアクセス・サンドボックス権限の復旧 |
| **整理・調整** | [`storage-clean`](./skills/storage-clean/SKILL.md) | キャッシュ・Docker/WSL・OS ログの安全なディスク回収 |
| **整理・調整** | [`path-convert`](./skills/path-convert/SKILL.md) | Windows UNC・macOS `smb://`・`/Volumes` パスの相互変換 |
| **整理・調整** | [`desktop-tune`](./skills/desktop-tune/SKILL.md) | 常時給電 macOS のスリープ・USB/オーディオ安定化と充電制御 |
| **監視・自動化** | [`processes-monitor`](./skills/processes-monitor/SKILL.md) | 長時間ジョブ・ビルド・サービスのハートビート死活監視 |
| **監視・自動化** | [`folder-watch`](./skills/folder-watch/SKILL.md) | フォルダ変更をトリガーにしたコマンド実行・バックアップ・通知 |
| **自己メンテナンス** | [`codex-optimize`](./skills/codex-optimize/SKILL.md) | ローカル `.codex` ログ・Worktree 整理と SQLite/JSONL 整合性維持 |

## クイックスタート

```bash
npx skills add VintLin/vint-computer-care
```

```bash
npx skills add VintLin/vint-computer-care --list
npx skills add VintLin/vint-computer-care --skill computer-health
```

## アーキテクチャと境界

- **読み取り専用の診断を優先**：まず現状を確認し、ロールバック可能な最小変更のみを提案します。
- **高リスク操作の事前確認**：削除・システム設定変更・プロセス終了・常駐自動化の前には、範囲・リスク・ロールバック手順・検証方法を明示します。
- 変更履歴と詳細は [`CHANGELOG.md`](./CHANGELOG.md) と [`skills/`](./skills) を参照してください。

## Star History

<a href="https://www.star-history.com/#VintLin/vint-computer-care&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=VintLin/vint-computer-care&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=VintLin/vint-computer-care&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=VintLin/vint-computer-care&type=Date" />
 </picture>
</a>

## ライセンス

[MIT](./LICENSE)
