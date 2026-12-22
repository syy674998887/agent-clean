# agent-clean

[![Agent Skills 格式](https://img.shields.io/badge/Format-Agent%20Skills-30363d?style=flat)](SKILL.md) ![只读审计](https://img.shields.io/badge/Audit-Read--only-3978a8?style=flat) [![MIT 许可证](https://img.shields.io/github/license/syy674998887/agent-clean?label=License&color=2e8555&style=flat)](LICENSE)

[English](README.md) · **简体中文**

查找残留安装包、IDE 扩展安装残留、闲置插件和失效的项目配置。支持 Claude（Code、Desktop 和 Cowork）、OpenAI Codex、Google Antigravity（`agy` 和桌面端）、Grok（Build 和 Grok Bot）及 OpenCode。

## 快速开始

在有权读取目标文件的客户端中安装一次，即可盘点本机所有受支持的客户端。

[下载 ZIP](https://github.com/syy674998887/agent-clean/archive/refs/heads/main.zip) 并解压。只需把根目录的 `SKILL.md` 复制到 `<技能目录>/agent-clean/SKILL.md`。下表列出各客户端的技能目录。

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

可以检查所有受支持的客户端、单个客户端或某项设置。只有指定检查或要求深度盘点时，才会纳入仍在使用的浏览器和 WebView 缓存、外围管理工具及其数据库备份。

- “用 agent-clean 列出残留安装包和安装中断的 IDE 扩展。哪些文件还要留着更新或回退？”
- “项目迁移后，Codex 的信任设置、已保存工作区和 MCP 命令里还有哪些旧路径？逐项说明移除的影响。”
- “检查 Claude 有没有后台任务还在用这个版本的插件。”

## 如何看结果

先只读盘点，按客户端列出**可选清理项**、**保留项**和**待核实项**。多个路径通过硬链接共用同一份文件时，只有选中全部路径才计入可释放空间，且只计算一次。盘点会跳过系统临时文件，仍会检查指向临时目录的持久配置。

深度盘点只扩大检查范围。你明确要求修改具体项目后，智能体会在操作前复核，操作后验证。

常规盘点跳过对话。若文件可能仍被会话使用，只查相关会话的必要信息。会话删除和会话残留进入[单独的处理流程](SKILL.md#session-handoff)。

[共用规则](SKILL.md#shared-audit) · [Claude](SKILL.md#claude) · [Codex](SKILL.md#openai-codex) · [Antigravity](SKILL.md#google-antigravity) · [Grok](SKILL.md#grok) · [OpenCode](SKILL.md#opencode)
