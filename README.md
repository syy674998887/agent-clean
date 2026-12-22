# agent-clean

[![Agent Skills format](https://img.shields.io/badge/Format-Agent%20Skills-30363d?style=flat)](SKILL.md) ![Read-only audit](https://img.shields.io/badge/Audit-Read--only-3978a8?style=flat) [![MIT License](https://img.shields.io/github/license/syy674998887/agent-clean?label=License&color=2e8555&style=flat)](LICENSE)

**English** · [简体中文](README.zh-CN.md)

Find leftover installers, incomplete IDE extension installs, unused plugins and stale project settings for Claude (Code, Desktop and Cowork), OpenAI Codex, Google Antigravity (`agy` and Desktop), Grok (Build and Grok Bot) and OpenCode.

## Quick start

Install once in a client with read access to the files you want to check. It can audit any supported client on the same machine.

[Download the ZIP](https://github.com/syy674998887/agent-clean/archive/refs/heads/main.zip) and extract it. Copy only the root `SKILL.md` to `<skills directory>/agent-clean/SKILL.md`. Choose the directory for the client running the audit.

| Client | User skills directory | Documentation |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | [Claude Code skills](https://code.claude.com/docs/en/skills) |
| OpenAI Codex | `~/.agents/skills/` | [Codex skills](https://learn.chatgpt.com/docs/build-skills) |
| Antigravity CLI (`agy`) | `~/.gemini/config/skills/` | [Customization discovery](https://antigravity.google/docs/customization-discovery/) |
| Grok Build | `~/.grok/skills/` | [Grok Build skills](https://docs.x.ai/build/features/skills-plugins-marketplaces) |
| OpenCode | `~/.config/opencode/skills/` | [OpenCode skills](https://opencode.ai/docs/skills/) |

If your client supports GitHub installation, you can also ask it directly.

```text
Install the skill at the root of https://github.com/syy674998887/agent-clean under the name agent-clean.
```

## Ask for an audit

Check all supported clients, one client or a single setting. Browser and WebView caches still in use, separate management tools and their database backups require an explicit request or a deeper audit.

- “Use agent-clean to list leftover installers and interrupted extension installs. Which files are still needed for updates or rollback?”
- “I moved a project. Find its old path in Codex trust settings, saved workspaces and MCP commands. What would change if I removed each reference?”
- “Check whether any Claude jobs still use this plugin version.”

## What to expect

The read-only audit lists **cleanup options**, **items to keep** and **unverified findings** by client. If several paths are hard links to one file, its size counts once and only when all links are selected. The agent checks settings that point to temporary folders but skips OS temp files.

A deeper audit expands the search. Changes require your explicit request. The agent rechecks selected items before acting and verifies the result.

Routine audits skip conversations. If a file may be in use, the agent checks only the relevant session metadata. Session deletion and related residue go through [separate review](SKILL.md#session-handoff).

[Shared audit](SKILL.md#shared-audit) · [Claude](SKILL.md#claude) · [Codex](SKILL.md#openai-codex) · [Antigravity](SKILL.md#google-antigravity) · [Grok](SKILL.md#grok) · [OpenCode](SKILL.md#opencode)
