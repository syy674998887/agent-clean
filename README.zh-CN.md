# agent-clean

[![Agent Skills 格式](https://img.shields.io/badge/Format-Agent%20Skills-30363d?style=flat)](SKILL.md) ![只读审计](https://img.shields.io/badge/Audit-Read--only-3978a8?style=flat) [![MIT 许可证](https://img.shields.io/github/license/syy674998887/agent-clean?label=License&color=2e8555&style=flat)](LICENSE)

[English](README.md) · **简体中文**

盘点 Claude（Code、Desktop 和 Cowork）、OpenAI Codex、Google Antigravity（`agy` 和桌面端）、Grok（Build 和 Grok Bot 桌面端）及 OpenCode 的本地存储。可以单查一个客户端，也可以联合盘点，找出失效的项目配置、插件和更新残留，以及会话仍需使用的文件。

## 快速开始

选择能读取待盘点数据的客户端。安装一次即可盘点该客户端有权读取的所有受支持产品。

手动安装时，下载并解压 ZIP，从解压后的文件夹中取出 `SKILL.md`，放到 `<技能目录>/agent-clean/SKILL.md`。下表列出了各客户端的技能目录。[下载 ZIP](https://github.com/syy674998887/agent-clean/archive/refs/heads/main.zip)

| 客户端 | 用户技能目录 | 官方说明 |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | [Claude Code 技能](https://code.claude.com/docs/en/skills) |
| OpenAI Codex | `~/.agents/skills/` | [Codex 技能](https://learn.chatgpt.com/docs/build-skills) |
| Antigravity CLI（`agy`） | `~/.gemini/config/skills/` | [自定义配置发现规则](https://antigravity.google/docs/customization-discovery/) |
| Grok Build | `~/.grok/skills/` | [Grok Build 技能](https://docs.x.ai/build/features/skills-plugins-marketplaces) |
| OpenCode | `~/.config/opencode/skills/` | [OpenCode 技能](https://opencode.ai/docs/skills/) |

如果客户端支持从 GitHub 安装技能，也可以直接发这句话。

```text
请安装 https://github.com/syy674998887/agent-clean 仓库根目录的技能，名称用 agent-clean。
```

## 发起盘点

- “用 agent-clean 查 Claude 的旧项目路径，看看哪些 MCP 配置还在引用它们。”
- “用 agent-clean 查这份压缩文件，看看还有哪个 Codex 会话需要它。”
- “用 agent-clean 查从 Antigravity 桌面端导入 CLI 的那条会话，看看它还引用哪些产物。”
- “用 agent-clean 检查一条在 Grok Build 里搜不到的会话。”
- “用 agent-clean 查 OpenCode 撤销工作区修改时是否还需要这些快照。”
- “用 agent-clean 一起盘点本机受支持的智能体。哪些可以清理，哪些需要保留？请说明原因。”

盘点从只读检查开始。持久配置中指向临时目录的字段也会核对，磁盘占用估算会排除系统临时文件。清理前，智能体会复核你选中的每一项。[共用规则](SKILL.md#shared-audit) · [Claude](SKILL.md#claude) · [Codex](SKILL.md#openai-codex) · [Antigravity](SKILL.md#google-antigravity) · [Grok](SKILL.md#grok) · [OpenCode](SKILL.md#opencode)
