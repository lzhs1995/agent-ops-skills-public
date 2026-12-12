<div align="center">

<img src="assets/logo.svg" width="128" height="128" alt="Agent Ops Skills logo">

# Agent Ops Skills

**Two agent skills: Baidu Netdisk transfers that resume the original attempt and verify downloads by full hash, and disk cleanup that stays within a bounded, authorized plan.**

[![Portable checks](https://github.com/lzhs1995/agent-ops-skills-public/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/lzhs1995/agent-ops-skills-public/actions/workflows/test.yml)
![Python 3.11+, standard library only](https://img.shields.io/badge/Python-3.11%2B_standard_library-356484)
![macOS · Windows](https://img.shields.io/badge/platform-macOS_%C2%B7_Windows-555)

English · [繁體中文](README.zh-TW.md)

[Watch the demo](#demo) · [Try the commands](#try-the-command-interfaces) · [Use with an agent](#use-with-an-agent) · [Verify a checkout](#verify-a-checkout) · [Changelog](#changelog) · [Citation](#citation) · [Star History](#star-history)

</div>

[Agent compatibility](docs/AGENT_COMPATIBILITY.md) · [Installation](docs/INSTALLATION.md) · [Publication notes](docs/PUBLICATION.md)

Two portable skills for verified Baidu Netdisk transfers and bounded local disk maintenance. Python 3.11+; the core has no third-party Python dependencies.

| Skill | What it does |
| --- | --- |
| [baidu-netdisk-transfer](skills/baidu-netdisk-transfer/SKILL.md) | Plan transfers, resume original attempts, and verify independent downloads against full hashes. |
| [local-disk-maintenance](skills/local-disk-maintenance/SKILL.md) | Inspect capacity, prepare bounded plans, and verify authorized cleanup or APFS compression. |

<a id="demo"></a>

<a href="https://www.youtube.com/watch?v=2yx7o8pbXxM"><img src="https://i.ytimg.com/vi/2yx7o8pbXxM/maxresdefault.jpg" alt="Baidu Netdisk round-trip check" width="560"></a>
<br><sub>Baidu Netdisk round-trip check (1:24) · English / 繁體中文 captions</sub>

Watch the terminal [read back the receipts from a real Baidu Netdisk transfer](https://www.youtube.com/watch?v=2yx7o8pbXxM), showing that a 29-byte sample downloaded into an empty directory has the same SHA-256 as the original.

## Features

![Three XTerm receipt views showing upload status, download verification and a disk cleanup preview](assets/features.png)

*Figure 1. The [published demo](https://www.youtube.com/watch?v=2yx7o8pbXxM) uses a dedicated XTerm display to read selected fields from saved CLI receipts. The sample file contains 29 bytes of synthetic data.*

### 1. Read the upload receipt

The upload receipt reports `UPLOADED` and a remote size of 29 bytes. Verification is still pending here. Keep the original task so the independent download can be checked against the same transfer.

### 2. Verify the downloaded bytes

The sample was downloaded into an empty directory. The full SHA-256 values of the source and downloaded copy match, and `cmp` exits with code 0. The verification receipt reports `VERIFIED`.

### 3. Preview disk cleanup

The disk scan lists one candidate totalling 29 bytes and reports `scan_partial=false`. This is the size in the plan. Actual space recovered is measured by sampling capacity after an authorized operation.

## Architecture

![The netdisk path from a source manifest to an independently verified download, and the separate disk planning and capacity checks](assets/architecture.png)

*Figure 2. Solid arrows show requests or actions. Dashed arrows show reads or results.*

- **Plan and resume a transfer.** `agent-netdisk` records the source identity, full SHA-256 and block digests in the task. The plan selects an OpenAPI, Web or desktop route. On the desktop route the task records that a native action is required. [Transfer planner](agentops/netdisk.py)
- **Verify the return trip.** The verifier checks the separate downloaded file against the original size and SHA-256. It also checks the download receipt or recorded remote observation that ties the bytes to the intended task and destination. [Transfer guide](skills/baidu-netdisk-transfer/SKILL.md)
- **Plan disk work.** `agent-disk` samples available space and lists eligible files under the configured roots. Applying a plan requires separate authorization and a recheck of the selected files. The macOS guide also describes optional previews with the external Mole command. [Disk implementation](agentops/disk.py) · [Mole guidance](skills/local-disk-maintenance/references/floor-sampling-and-mole.md)

## Try the command interfaces

From the repository root, these commands show help without installing skills or starting an operation:

```sh
python3 -B skills/baidu-netdisk-transfer/scripts/netdisk.py --help
python3 -B skills/local-disk-maintenance/scripts/disk.py --help
python3 -B tools/install.py
```

The installer defaults to a preview. Read [what installation changes](docs/INSTALLATION.md) before using `--apply`. Existing credentials, profiles, runtime releases and operation receipts stay on the local machine. Installing skills does not authorize an upload or cleanup.

## Use with an agent

> Read AGENTS.md and skills/local-disk-maintenance/SKILL.md in my agent-ops-skills-public checkout, then show me a capacity report and a bounded cleanup plan. Do not clean anything yet.

Point the agent to the selected `SKILL.md`, then ask it to use the bundled script. [AGENTS.md](AGENTS.md) lists the rules for changing this repository. The local installer manages the two skills in existing Codex, Claude Code and Gemini directories, plus a shared `.agents/skills` entry. Other agents can read the same Markdown and execute the same CLI; automatic discovery is not claimed for clients without a tested adapter.

[Agent compatibility](docs/AGENT_COMPATIBILITY.md) distinguishes portable CLI access, installer coverage and live client validation. No network service or MCP server is required by this package.

## Verify a checkout

```sh
python3 -B -m unittest discover -s tests -v
python3 -B tools/secret_check.py --history
```

CI runs both commands on Ubuntu and Windows with Python 3.14. A local run at `c78ec06` on 2026-12-05 ended like this; `history_blobs` varies with the refs in your clone:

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

Use `tools/secret_check.py --root .` for an exported folder without Git history. Tests use isolated fixtures. Real transfers require a separately authorized account, exact source and destination, and independent download verification; a successful fixture test is not a live account test.

## Release status

**Published source snapshot:** [lzhs1995/agent-ops-skills-public](https://github.com/lzhs1995/agent-ops-skills-public).

The original source snapshot did not include a `LICENSE` file; this export adds no new license. Downloading the repository does not automatically install skills or change installed runtimes. Transfers and cleanup require their own authorization. Original private history, device profiles and operational receipts are not included. See [publication notes](docs/PUBLICATION.md).

## Related projects

![Figure 3. The disk maintenance skill documents Mole as an optional macOS preview tool.](assets/related-projects.png)

Checked on 2026-12-09 at 01:27 Taipei time. GitHub identifies this repository and all five projects below as non-forks.

### External tool

| Project | Role | Stars | SPDX | Latest `main` commit (UTC) |
| --- | --- | ---: | --- | --- |
| [tw93/Mole](https://github.com/tw93/Mole) | Optional macOS preview tool. Its analysis command opens a Go disk analyzer. The skill describes using the preview before measuring available space. [Source](https://github.com/tw93/Mole/blob/4dfb79354ccb9e8ae573dc90c57b1f93e5fddd8e/bin/analyze.sh#L8-L15) | 77,585 | GPL-3.0 | [2026-12-08 16:04:48](https://github.com/tw93/Mole/commit/4dfb79354ccb9e8ae573dc90c57b1f93e5fddd8e) |

This documentation update uses no Mole code. [Preview and measurement guide](https://github.com/lzhs1995/agent-ops-skills-public/blob/3bd47153f768d8cd366b17e0a47f250dbabbab97/skills/local-disk-maintenance/references/floor-sampling-and-mole.md#L50-L61)

What they share: both help decide what to remove from a Mac, and both can show a preview before anything is deleted (`mo clean --dry-run`, `agent-disk plan`). Where they differ: Mole is a general cleaner, uninstaller, disk analyzer and system monitor that picks targets from its own cleanup categories. `agent-disk` acts only on files saved in a plan with their identity and SHA-256, needs separate authorization to apply that plan, and reports recovered space from capacity samples taken after the operation, not from a size estimate. [Mole features](https://github.com/tw93/Mole#features)

### Related tools by the same maintainer

| Project | Role | Stars | SPDX | Latest `main` commit (UTC) |
| --- | --- | ---: | --- | --- |
| [ccc](https://github.com/lzhs1995/ccc) | Resumes stalled Codex or Claude Code sessions in the same terminal. [Source](https://github.com/lzhs1995/ccc/blob/719b3ca9f5be710c4f3ab915fda2f9a99b46352b/cmux_codex_watch.py#L4654-L4661) | 0 | MIT | [2026-12-01 09:21:16](https://github.com/lzhs1995/ccc/commit/719b3ca9f5be710c4f3ab915fda2f9a99b46352b) |
| [cross-device-remote](https://github.com/lzhs1995/cross-device-remote) | Runs authorized work on a Windows PC from a Mac and returns the result for verification. [Source](https://github.com/lzhs1995/cross-device-remote/blob/4b97b5f5c2cdf5bdb3a430cb8e046f08d7a5140f/scripts/wbagent.py#L396-L407) | 0 | MIT | [2026-12-05 20:52:36](https://github.com/lzhs1995/cross-device-remote/commit/4b97b5f5c2cdf5bdb3a430cb8e046f08d7a5140f) |
| [runtime-recovery-kit](https://github.com/lzhs1995/runtime-recovery-kit) | Provides bounded diagnostics and synthetic recovery checks, including a terminal input-mode reset. [Source](https://github.com/lzhs1995/runtime-recovery-kit/blob/7911727fb68884fd94eae4c3ab23fb36ac6f272e/scripts/terminal_modes.sh#L1-L6) | 0 | Unspecified | [2026-12-05 21:27:27](https://github.com/lzhs1995/runtime-recovery-kit/commit/7911727fb68884fd94eae4c3ab23fb36ac6f272e) |
| [multi-agent-collaboration](https://github.com/lzhs1995/multi-agent-collaboration) | Coordinates assignments and evidence-based handoffs between existing agent sessions. [Source](https://github.com/lzhs1995/multi-agent-collaboration/blob/992b4482785d07379706237338619053c01349d7/scripts/collaboration_profile.py#L40-L49) | 0 | MIT | [2026-12-08 12:59:46](https://github.com/lzhs1995/multi-agent-collaboration/commit/992b4482785d07379706237338619053c01349d7) |

## Changelog

| Date | Changes | Pull request |
| --- | --- | --- |
| 2026-12-09 | Added feature, architecture and related-project sections to the English and Traditional Chinese READMEs, with diagrams and source notes. | [#3](https://github.com/lzhs1995/agent-ops-skills-public/pull/3) |
| 2026-12-06 | Refreshed the README front page, added agent hand-off guidance, and documented real test and privacy-check output. | [#2](https://github.com/lzhs1995/agent-ops-skills-public/pull/2) |
| 2026-12-01 | Linked the project demonstration video from the English and Traditional Chinese introductions. | [#1](https://github.com/lzhs1995/agent-ops-skills-public/pull/1) |

No tagged releases yet. Full history: [CHANGELOG.md](CHANGELOG.md) and [merged pull requests](https://github.com/lzhs1995/agent-ops-skills-public/pulls?q=is%3Apr+is%3Amerged).

## Citation

If Agent Ops Skills contributes to published work, please cite it:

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

GitHub's "Cite this repository" button in the sidebar produces the same APA and BibTeX entries from [CITATION.cff](CITATION.cff).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=lzhs1995/agent-ops-skills-public&type=Date)](https://star-history.com/#lzhs1995/agent-ops-skills-public&Date)
