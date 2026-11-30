# agent-clean

[![Agent Skills format](https://img.shields.io/badge/Format-Agent%20Skills-30363d?style=flat)](SKILL.md) ![Read-only audit](https://img.shields.io/badge/Audit-Read--only-3978a8?style=flat) [![MIT License](https://img.shields.io/github/license/syy674998887/agent-clean?label=License&color=2e8555&style=flat)](LICENSE)

**English** · [简体中文](README.zh-CN.md)

Audit local storage for Claude (Code, Desktop and Cowork), OpenAI Codex, Google Antigravity (`agy` and the desktop app), Grok (Build and the Grok Bot desktop app), and OpenCode. Check one client or several together for stale project settings, plugin and update leftovers, and files still needed by a session.

## Quick start

Choose a client that can read the data you want to audit. One installation can audit any supported product that client can access.

For a manual install, download the ZIP and extract it. Copy `SKILL.md` from the extracted folder to `<skills directory>/agent-clean/SKILL.md`, using the directory for your client below. [Download ZIP](https://github.com/syy674998887/agent-clean/archive/refs/heads/main.zip)

| Client | User skills directory | Documentation |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | [Claude Code skills](https://code.claude.com/docs/en/skills) |
| OpenAI Codex | `~/.agents/skills/` | [Codex skills](https://learn.chatgpt.com/docs/build-skills) |
| Antigravity CLI (`agy`) | `~/.gemini/config/skills/` | [Customization discovery](https://antigravity.google/docs/customization-discovery/) |
| Grok Build | `~/.grok/skills/` | [Grok Build skills](https://docs.x.ai/build/features/skills-plugins-marketplaces) |
| OpenCode | `~/.config/opencode/skills/` | [OpenCode skills](https://opencode.ai/docs/skills/) |

If your client supports installing a skill from GitHub, you can ask it directly.

```text
Install the skill at the root of https://github.com/syy674998887/agent-clean under the name agent-clean.
```

## Ask for an audit

- “Use agent-clean to find old project paths in Claude and check which MCP settings still refer to them.”
- “Use agent-clean to check whether another Codex session still needs this compressed file.”
- “Use agent-clean to trace the artifacts for an Antigravity conversation I imported from the desktop app.”
- “Use agent-clean to check a Grok Build session that is missing from search.”
- “Use agent-clean to find out whether OpenCode still needs these snapshots for undo.”
- “Use agent-clean to audit the supported agents on this machine. What could I clean up, what should I keep, and why?”

The audit starts read-only. It checks persistent settings that point into temporary folders and excludes OS temporary files from space estimates. Before cleanup, the agent rechecks each item you select. [Shared audit](SKILL.md#shared-audit) · [Claude](SKILL.md#claude) · [Codex](SKILL.md#openai-codex) · [Antigravity](SKILL.md#google-antigravity) · [Grok](SKILL.md#grok) · [OpenCode](SKILL.md#opencode)
