<div align="center">

<img src="assets/logo.svg" width="128" height="128" alt="Agent Ops Skills 標誌">

# Agent Ops Skills

**兩項 agent 技能：百度網盤傳輸沿原嘗試續傳、以完整雜湊驗證回下載；磁碟清理只在有界且已授權的清單內進行。**

[![Portable checks](https://github.com/lzhs1995/agent-ops-skills-public/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/lzhs1995/agent-ops-skills-public/actions/workflows/test.yml)
![Python 3.11+, standard library only](https://img.shields.io/badge/Python-3.11%2B_standard_library-356484)
![macOS · Windows](https://img.shields.io/badge/platform-macOS_%C2%B7_Windows-555)

[English](README.md) · 繁體中文

[觀看示範](#demo) · [先檢查命令介面](#先檢查命令介面) · [跨 Agent 使用](#跨-agent-使用) · [驗證來源](#驗證來源) · [更新紀錄](#更新紀錄) · [引用](#引用) · [Star 歷史](#star-歷史)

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

## 功能

![三個 XTerm 回執畫面依序顯示上傳狀態、下載驗證及磁碟清理預覽](assets/features.png)

*圖 1. [公開示範影片](https://www.youtube.com/watch?v=2yx7o8pbXxM)以獨立的 XTerm 畫面讀回已儲存的 CLI 回執，只顯示選定欄位。範例檔案含 29 位元組的合成資料。*

### 1. 讀取上傳回執

上傳回執顯示 `UPLOADED`，遠端檔案大小為 29 位元組，此時仍待驗證。保留原始任務，才能把後續獨立下載的結果與同一次傳輸核對。

### 2. 驗證下載內容

範例檔案下載至空目錄後，來源與下載副本的完整 SHA-256 相符，`cmp` 也傳回結束碼 0。驗證回執顯示 `VERIFIED`。

### 3. 預覽磁碟清理

磁碟掃描列出一個候選檔案，合計 29 位元組，並顯示 `scan_partial=false`。這是計畫列出的容量。要知道實際釋放多少空間，須在獲授權的操作後重新量測可用容量。

## 架構

![網盤傳輸從來源清單到獨立下載驗證的流程，以及另一條磁碟規劃與容量核查流程](assets/architecture.png)

*圖 2. 實線表示請求或操作，虛線表示讀取或傳回結果。*

- **規劃及續傳。** `agent-netdisk` 將來源檔案身分、完整 SHA-256 與分塊摘要記入任務。計畫選定 OpenAPI、網頁或桌面用戶端路徑；桌面路徑會記下仍需透過原生用戶端操作。[傳輸規劃程式](agentops/netdisk.py)
- **核對回下載的檔案。** 驗證程式比較獨立下載副本與原始檔案的大小及 SHA-256，並核對下載回執或遠端觀察紀錄，確認這份副本來自指定任務與目的地。[網盤傳輸指南](skills/baidu-netdisk-transfer/SKILL.md)
- **規劃磁碟作業。** `agent-disk` 量測可用空間，並在設定的根目錄下列出符合條件的檔案。套用計畫前須另取得授權，再次核對選取的檔案。macOS 指南另外說明如何使用外部工具 Mole 預覽。[磁碟程式](agentops/disk.py) · [Mole 使用說明](skills/local-disk-maintenance/references/floor-sampling-and-mole.md)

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

![圖 3. 磁碟維護技能說明如何選用 Mole 在 macOS 預覽磁碟用量。](assets/related-projects.png)

核查於臺北時間 2026-12-09 01:27。GitHub 將本儲存庫與下列五個專案均標示為非 fork。

### 外部工具

| 專案 | 用途 | 星標 | SPDX | `main` 最近提交（UTC） |
| --- | --- | ---: | --- | --- |
| [tw93/Mole](https://github.com/tw93/Mole) | macOS 可選用的預覽工具。其分析命令會開啟以 Go 撰寫的磁碟分析器。技能說明如何先預覽，再量測實際可用空間。 [原始碼](https://github.com/tw93/Mole/blob/4dfb79354ccb9e8ae573dc90c57b1f93e5fddd8e/bin/analyze.sh#L8-L15) | 77,585 | GPL-3.0 | [2026-12-08 16:04:48](https://github.com/tw93/Mole/commit/4dfb79354ccb9e8ae573dc90c57b1f93e5fddd8e) |

本次文件更新未複製 Mole 的程式碼。 [預覽與容量量測指南](https://github.com/lzhs1995/agent-ops-skills-public/blob/3bd47153f768d8cd366b17e0a47f250dbabbab97/skills/local-disk-maintenance/references/floor-sampling-and-mole.md#L50-L61)

相同點：兩者都協助判斷 Mac 上哪些檔案可以移除，也都能在刪除前先預覽（`mo clean --dry-run`、`agent-disk plan`）。不同點：Mole 是通用的清理、解除安裝、磁碟分析與系統監看工具，依自己的清理類別選取目標。`agent-disk` 只處理計畫中記錄了檔案身分與 SHA-256 的檔案，套用計畫前須另取得授權，回收量以操作後量測的可用容量為準，不採用估計大小。[Mole 功能](https://github.com/tw93/Mole#features)

### 同一維護者的相關工具

| 專案 | 用途 | 星標 | SPDX | `main` 最近提交（UTC） |
| --- | --- | ---: | --- | --- |
| [ccc](https://github.com/lzhs1995/ccc) | 在原終端裡繼續執行停住的 Codex 或 Claude Code 工作階段。 [原始碼](https://github.com/lzhs1995/ccc/blob/719b3ca9f5be710c4f3ab915fda2f9a99b46352b/cmux_codex_watch.py#L4654-L4661) | 0 | MIT | [2026-12-01 09:21:16](https://github.com/lzhs1995/ccc/commit/719b3ca9f5be710c4f3ab915fda2f9a99b46352b) |
| [cross-device-remote](https://github.com/lzhs1995/cross-device-remote) | 從 Mac 在 Windows 電腦上執行已獲授權的工作，再取回結果核驗。 [原始碼](https://github.com/lzhs1995/cross-device-remote/blob/4b97b5f5c2cdf5bdb3a430cb8e046f08d7a5140f/scripts/wbagent.py#L396-L407) | 0 | MIT | [2026-12-05 20:52:36](https://github.com/lzhs1995/cross-device-remote/commit/4b97b5f5c2cdf5bdb3a430cb8e046f08d7a5140f) |
| [runtime-recovery-kit](https://github.com/lzhs1995/runtime-recovery-kit) | 提供限定範圍的診斷與合成復原檢查，包括重設終端輸入模式。 [原始碼](https://github.com/lzhs1995/runtime-recovery-kit/blob/7911727fb68884fd94eae4c3ab23fb36ac6f272e/scripts/terminal_modes.sh#L1-L6) | 0 | 未標示 | [2026-12-05 21:27:27](https://github.com/lzhs1995/runtime-recovery-kit/commit/7911727fb68884fd94eae4c3ab23fb36ac6f272e) |
| [multi-agent-collaboration](https://github.com/lzhs1995/multi-agent-collaboration) | 協調既有 agent 工作階段之間的分工、交接及交付證據。 [原始碼](https://github.com/lzhs1995/multi-agent-collaboration/blob/992b4482785d07379706237338619053c01349d7/scripts/collaboration_profile.py#L40-L49) | 0 | MIT | [2026-12-08 12:59:46](https://github.com/lzhs1995/multi-agent-collaboration/commit/992b4482785d07379706237338619053c01349d7) |

## 更新紀錄

| 日期 | 改動 | 合併 PR |
| --- | --- | --- |
| 2026-12-09 | 為中英文 README 新增功能、架構與相關專案章節，並加入圖稿與來源說明。 | [#3](https://github.com/lzhs1995/agent-ops-skills-public/pull/3) |
| 2026-12-06 | 更新 README 首頁，補充 agent 交接指引，以及實際測試與隱私檢查輸出。 | [#2](https://github.com/lzhs1995/agent-ops-skills-public/pull/2) |
| 2026-12-01 | 在中英文介紹中加入專案示範影片連結。 | [#1](https://github.com/lzhs1995/agent-ops-skills-public/pull/1) |

目前尚無標記版本。完整紀錄見 [CHANGELOG.md](CHANGELOG.md) 與[已合併的 PR](https://github.com/lzhs1995/agent-ops-skills-public/pulls?q=is%3Apr+is%3Amerged)。

## 引用

如果 Agent Ops Skills 對已發表的研究有幫助，請引用：

```text
Lu, R. Agent Ops Skills [Computer software]. https://github.com/lzhs1995/agent-ops-skills-public
```

```bibtex
@software{Lu_Agent_Ops_Skills,
author = {Lu, Ruipeng},
title = {{Agent Ops Skills}},
url = {https://github.com/lzhs1995/agent-ops-skills-public}
}
```

GitHub 儲存庫側欄的「Cite this repository」按鈕會根據 [CITATION.cff](CITATION.cff) 給出相同的 APA 與 BibTeX 條目。

## Star 歷史

[![Star History Chart](https://api.star-history.com/svg?repos=lzhs1995/agent-ops-skills-public&type=Date)](https://star-history.com/#lzhs1995/agent-ops-skills-public&Date)
