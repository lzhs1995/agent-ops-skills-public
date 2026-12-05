<div align="center">

<img src="assets/logo.svg" width="128" height="128" alt="Agent Ops Skills logo">

# Agent Ops Skills

**Two agent skills: Baidu Netdisk transfers that resume the original attempt and verify downloads by full hash, and disk cleanup that stays within a bounded, authorized plan.**

[![Portable checks](https://github.com/lzhs1995/agent-ops-skills-public/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/lzhs1995/agent-ops-skills-public/actions/workflows/test.yml)
![Python 3.11+, standard library only](https://img.shields.io/badge/Python-3.11%2B_standard_library-356484)
![macOS · Windows](https://img.shields.io/badge/platform-macOS_%C2%B7_Windows-555)
![No license file](https://img.shields.io/badge/license-none_added-lightgrey)

English · [繁體中文](README.zh-TW.md)

[Watch the demo](#demo) · [Try the commands](#try-the-command-interfaces) · [Use with an agent](#use-with-an-agent) · [Verify a checkout](#verify-a-checkout)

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

- [ccc](https://github.com/lzhs1995/ccc): continues stalled Codex or Claude Code sessions in the same terminal.
- [cross-device-remote](https://github.com/lzhs1995/cross-device-remote): runs authorized work on a Windows PC from a Mac agent and brings back verified results.
- [runtime-recovery-kit](https://github.com/lzhs1995/runtime-recovery-kit): synthetic recovery checks and bounded diagnostics for agent runtimes.
- [multi-agent-collaboration](https://github.com/lzhs1995/multi-agent-collaboration): evidence-bound handoffs between Codex and Claude Code in macOS terminals.
