<div align="center">

<img src="assets/logo.svg" width="128" height="128" alt="Agent Ops Skills 標誌">

# Agent Ops Skills

**兩項 agent 技能：百度網盤傳輸沿原嘗試續傳、以完整雜湊驗證回下載；磁碟清理只在有界且已授權的清單內進行。**

[![Portable checks](https://github.com/lzhs1995/agent-ops-skills-public/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/lzhs1995/agent-ops-skills-public/actions/workflows/test.yml)
![Python 3.11+, standard library only](https://img.shields.io/badge/Python-3.11%2B_standard_library-356484)
![macOS · Windows](https://img.shields.io/badge/platform-macOS_%C2%B7_Windows-555)
![No license file](https://img.shields.io/badge/license-none_added-lightgrey)

[English](README.md) · 繁體中文

[觀看示範](#demo) · [先檢查命令介面](#先檢查命令介面) · [跨 Agent 使用](#跨-agent-使用) · [驗證來源](#驗證來源)

</div>

[跨 Agent 相容性](docs/AGENT_COMPATIBILITY.md) · [安裝說明](docs/INSTALLATION.md) · [發布說明](docs/PUBLICATION.md)

提供兩項可攜技能：百度網盤傳輸驗證與有界的本機磁碟維護。需要 Python 3.11 以上；核心僅使用 Python 標準函式庫。

| 技能 | 功能 |
| --- | --- |
| [baidu-netdisk-transfer](skills/baidu-netdisk-transfer/SKILL.md) | 規劃傳輸、沿原嘗試續傳，並以完整雜湊驗證獨立回下載。 |
| [local-disk-maintenance](skills/local-disk-maintenance/SKILL.md) | 檢查容量、產生有限清單，驗證已授權的清理或 APFS 壓縮。 |

<a id="demo"></a>

<a href="https://www.youtube.com/watch?v=2yx7o8pbXxM"><img src="https://i.ytimg.com/vi/2yx7o8pbXxM/maxresdefault.jpg" alt="百度網盤備份真的還原了嗎？用 SHA-256 驗證" width="560"></a>
<br><sub>百度網盤備份真的還原了嗎？用 SHA-256 驗證（1:24）· English / 繁體中文字幕</sub>

影片在終端機[回讀一次真實百度網盤傳輸的收據](https://www.youtube.com/watch?v=2yx7o8pbXxM)，比對原件與下載到空目錄的 29 位元組示範檔，確認兩者的 SHA-256 相同。

## 先檢查命令介面

在儲存庫根目錄執行下列命令，只顯示說明或安裝預覽，不會安裝技能、上傳或清理：

```sh
python3 -B skills/baidu-netdisk-transfer/scripts/netdisk.py --help
python3 -B skills/local-disk-maintenance/scripts/disk.py --help
python3 -B tools/install.py
```

安裝器預設為預覽。使用 `--apply` 前，請先閱讀[安裝會修改的項目](docs/INSTALLATION.md)。現有憑據、設定、執行版本與操作回執保留在本機；安裝技能不代表授權上傳或清理。

## 跨 Agent 使用

> 請讀我的 agent-ops-skills-public 工作副本中的 AGENTS.md 和 skills/local-disk-maintenance/SKILL.md，先給我容量報告和有界的清理清單，先不要清理任何東西。

讓 Agent 讀取所需技能的 `SKILL.md`，再透過隨附腳本操作。修改本儲存庫的規則見 [AGENTS.md](AGENTS.md)。安裝器管理現有 Codex、Claude Code、Gemini 的技能目錄，以及共用 `.agents/skills` 入口。其他 Agent 可使用相同 Markdown 與命令列；未經測試的客戶端不宣稱支援自動探索。

[相容性說明](docs/AGENT_COMPATIBILITY.md)分開列出命令列能力、安裝器涵蓋範圍與真實客戶端驗證。此套件本身不需要網路服務或 MCP 伺服器。

## 驗證來源

```sh
python3 -B -m unittest discover -s tests -v
python3 -B tools/secret_check.py --history
```

CI 在 Ubuntu 與 Windows 上以 Python 3.14 執行這兩條命令。以下是 2026-12-05 在 `c78ec06` 上本機執行的結尾；`history_blobs` 會隨克隆中的 refs 而不同：

```text
Ran 44 tests in 7.433s

OK
```

```json
{
  "status": "PASS",
  "worktree_files": 38,
  "staged_files": 38,
  "history_blobs": 5,
  "history_requested": true,
  "local_credentials_compared": 0,
  "findings": []
}
```

沒有 Git 歷史的匯出目錄請使用 `tools/secret_check.py --root .`。測試使用隔離的合成檔案；真實傳輸仍需個別授權的帳號、精確路徑與獨立回下載驗證，測試通過不能代替真實帳號驗收。

## 發布狀態

**來源快照已發布：** [lzhs1995/agent-ops-skills-public](https://github.com/lzhs1995/agent-ops-skills-public)。

原來源快照沒有附上 `LICENSE` 檔案，本次匯出未新增授權條款。下載儲存庫不會自動安裝技能或變更已安裝版本；傳輸或清理需要個別授權。未攜帶原私人 Git 歷史、裝置設定或操作回執。詳見[發布說明](docs/PUBLICATION.md)。

## 相關專案

- [ccc](https://github.com/lzhs1995/ccc)：在同一個終端機裡接續停下的 Codex 或 Claude Code 工作階段。
- [cross-device-remote](https://github.com/lzhs1995/cross-device-remote)：讓 Mac 上的 agent 在 Windows 電腦執行已授權工作並取回經校驗的結果。
- [runtime-recovery-kit](https://github.com/lzhs1995/runtime-recovery-kit)：Agent 執行環境的合成恢復檢查與有界診斷。
- [multi-agent-collaboration](https://github.com/lzhs1995/multi-agent-collaboration)：macOS 終端裡 Codex 與 Claude Code 的證據綁定交接。
