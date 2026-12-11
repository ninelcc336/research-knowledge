---
title: "Windows 多 Agent 共享 Skills 方案"
date: 2026-11-27
category: "Agent工程"
tags:
  - Agent Skills
  - Windows
  - Codex
  - Claude Code
  - CC Switch
---

# Windows 多 Agent 共享 Skills 方案

核查日期为 2026-11-27。范围为同一 Windows 用户下的本地 Agent，结合本机目录、客户端扫描结果、官方文档和分发工具源码。

## 建议

继续把 `C:\Users\Administrator\.agents\skills` 作为唯一维护目录。Codex、Pi 和 Grok Build 已经能直接发现其中的全部 11 个 Skill。本机 Antigravity 已改用 Google 文档给出的个人 `skills.json` 清单，`agy` 实测直接从共享目录发现全部 11 项。Claude Code 沿用本机已有的目录联接。WorkBuddy、Kiro 和 Trae 如果仍在使用，可先各接一个 Skill，在客户端确认识别后再扩展。

直接扫描共享目录、通过配置引用整个目录、通过整个目录联接接入，这三种方式都能让新增的 Skill 随客户端重新扫描出现。逐个目录联接也能共享已有 Skill 的更新，但每增加一个 Skill，需要为相应客户端新增一个联接。

## 各客户端怎么接

| 客户端 | 全局接入 | 核查依据 |
| --- | --- | --- |
| Codex CLI / 本地 Codex | 自动扫描 `~/.agents/skills`。 | 本机 CLI 0.171.0 的 `skills/list` 从该目录返回 11 项，均为启用状态。[OpenAI 文档](https://developers.openai.com/codex/skills#where-codex-loads-local-skills) |
| Pi | 自动扫描 `~/.agents/skills`。已有会话可用 `/reload`。 | 本机 1.6.1 的资源加载器返回 11 项。[Pi 文档](https://pi.dev/docs/latest/skills) |
| Grok Build | 本机版本直接扫描 `~/.agents/skills`。 | 本机 `agent` 1.0.92 的 `agent inspect --json` 列出 11 项，来源均为共享目录。 |
| Gemini CLI、OpenCode | 支持直接读取 `~/.agents/skills`。 | 依据官方文档，两款 CLI 本次未检测到可执行命令。[Gemini CLI](https://geminicli.com/docs/cli/skills/) · [OpenCode](https://opencode.ai/docs/skills/) |
| GitHub Copilot CLI、VS Code Copilot 本地会话 | 支持直接读取 `~/.agents/skills`。 | 本机检测到 VS Code 和 `.copilot/skills`，按官方文档确认路径，未在客户端验证启用。[Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) · [VS Code](https://code.visualstudio.com/docs/copilot/customization/agent-skills) |
| Claude Code | 在 `~/.claude/skills/<名称>` 建目录联接，指向共享目录下对应 Skill。 | 本机 2.1.332，已有 10 个联接，均能读到目标 `SKILL.md`。`who-am-i` 缺少对应联接。`synced` 是 Claude 自己使用的保留目录。官方确认支持逐个链接 Skill 文件夹。[Claude Code 文档](https://code.claude.com/docs/en/skills#choose-where-skills-load) |
| Antigravity App / CLI | 在 `~/.gemini/config/skills.json` 添加指向共享目录的条目。也可通过 `~/.gemini/config/skills/` 放入 Skill。 | 本机桌面端为 2.35.2。移除旧链接后，`agy` 1.5.18 的 `/skills` 从个人清单发现 11 个用户 Skill。桌面端发现结果以客户端列表为准。[Antigravity Skills](https://antigravity.google/docs/skills) · [加载规则](https://antigravity.google/docs/customization-discovery) |
| WorkBuddy | 可从 `~/.workbuddy/skills` 接入，先试一个目录联接。 | 本机存在该目录，CC Switch 的适配源码将 Skill 部署到该处。尚未在 WorkBuddy 内验证联接加载。[CC Switch 源码](https://github.com/farion1231/cc-switch/blob/v4.0.44/src-tauri/src/services/skill.rs) · [WorkBuddy 数据目录](https://github.com/farion1231/cc-switch/blob/v4.0.44/src-tauri/src/workbuddy_config.rs) |
| Kiro、Trae、Trae CN | 对应全局目录为 `~/.kiro/skills`、`~/.trae/skills`、`~/.trae-cn/skills`。 | 本机有目录和旧链接，仅据此不能确认仍在使用相应客户端。Kiro 路径来自官方文档，Trae 路径来自 Vercel 安装器。未在客户端验证联接加载。[Kiro](https://kiro.dev/docs/skills/) · [Vercel 客户端路径](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |

本机 Copilot、Kiro、Trae 和 Trae CN 各有两条悬空链接，指向主目录中已不存在的 `animejs` 和 `gsap`。Copilot 有一条有效的 `agent-reach` 链接。检查客户端列表时，以 Skill 实际来源和能否读到 `SKILL.md` 为准。

## Antigravity 本机配置迁移

本次按 Google 文档写入个人 `skills.json`，直接引用共享目录，并移除了原有的两级 Windows 目录符号链接。旧链接路径如下。

```text
~/.gemini/config/skills
  → ~/.gemini/skills
    → ~/.agents/skills
```

迁移后在新 `agy` 会话运行 `/skills`，原有 11 项全部列在 `C:/Users/Administrator/.agents/skills · From ~/.gemini/config` 下。桌面端可从 **Customizations → Installed → Skills & Rules** 查看用户 Skill 是否标为 **Global**。

## Antigravity 官方个人清单

本机 `C:/Users/Administrator/.gemini/config/skills.json` 的内容如下。已有 CLI 会话可用 `/skills reload` 刷新列表。按官方文档，`agy` 也会扫描 `~/.gemini/skills` 和 `~/.gemini/antigravity-cli/skills`，这些目录中的同名 Skill 优先于个人清单。[Antigravity 加载规则](https://antigravity.google/docs/customization-discovery)

```json
{
  "entries": [
    { "path": "C:/Users/Administrator/.agents/skills" }
  ]
}
```

## Claude Code 的增量接入示例

下面补的是本次发现主目录已有、Claude Code 对应入口缺少的 `who-am-i`。PowerShell 的 `New-Item` 会在目标名称已被占用时报告错误。创建后用 `Test-Path` 检查文件，再在新的 Claude Code 会话输入 `/who-am-i` 检查是否出现。[Claude Code 文档](https://code.claude.com/docs/en/skills) · [Microsoft 目录联接文档](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/mklink)

```powershell
$shared = Join-Path $env:USERPROFILE '.agents/skills'
$claudeSkills = Join-Path $env:USERPROFILE '.claude/skills'
$name = 'who-am-i'
$entry = Join-Path $claudeSkills $name
New-Item -ItemType Junction -Path $entry -Target (Join-Path $shared $name)
Test-Path -LiteralPath (Join-Path $entry 'SKILL.md')
```

对于只装共享 Skill 且尚无自己的 `skills` 目录的客户端，可以先验证单个联接，再考虑用整个 `skills` 目录联接。这样新增 Skill 也会自动出现在该目录里。本机用临时目录验证了 Windows 联接能读取原目录的修改和新增子目录。Claude Code 现有目录同时存放 `synced`，适合继续按 Skill 建联接。

## 什么时候用分发工具

| 方案 | 适合的用法 | 需要留意 |
| --- | --- | --- |
| 本机直接读、个人清单、Windows Junction | 主目录已经整理好，只需让各客户端读到同一份文件。对目前这台电脑改动最少。 | 逐个联接需要在新增 Skill 时补一次。 |
| CC Switch 桌面端 | 想在一个界面导入、更新并选择分发对象。已安装的 `4.0.10` 就支持在 **Skills → 存储与同步** 选择 **通用目录**，也能扫描已有的 `~/.agents/skills` 并接管；源码在目标已存在时沿用现有目录。 | `4.0.10` 的 Skill 管理覆盖 Claude Code、Codex 等。`4.0.44` 的应用能力表还包含 Antigravity、Copilot CLI 和 WorkBuddy。运行时直接扫描主目录的客户端仍会发现其中的 Skill。同步选「自动」时，符号链接失败会回退为复制。使用通用目录后，CC Switch 的「卸载」会操作主目录中的 Skill。[4.0.10 手册](https://github.com/farion1231/cc-switch/blob/v4.0.10/docs/user-manual/zh/3-extensions/3.3-skills.md) · [导入源码](https://github.com/farion1231/cc-switch/blob/v4.0.10/src-tauri/src/services/skill.rs) · [4.0.44 能力表](https://github.com/farion1231/cc-switch/blob/v4.0.44/src/config/appSpecs.ts) |
| Vercel `npx skills` | 从 Git 仓库或本地目录装入新的 Skill，安装时用 `-g` 和 `-a` 指定用户级范围及目标客户端。 | 安装器的链接模式在 Windows 使用 Junction，可处理多个厂商目录。适合作为新 Skill 的安装入口。手动往主目录添加 Skill 时，依赖单独联接的客户端仍需补接。[命令文档](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add) · [安装器源码](https://github.com/vercel-labs/skills/blob/main/src/installer.ts) |

能发现 Skill 和能执行其中的流程是两步。带 `scripts`、`references` 或 `assets` 的 Skill 应共享整个目录。带 Codex 专用插件工具名、Claude 专用指令或本机可执行文件的 Skill，换到另一款客户端时需要验证对应工具和依赖。普通 `SKILL.md` 配合相对路径引用最容易复用。WSL 或远端会话各有自己的用户目录，需要在对应环境配置来源。[Agent Skills 规范](https://agentskills.io/specification)

相邻专题涵盖项目记忆、Pi 能力和桌面管理器选型。[Agent 项目级记忆方案](./2026-08-20-Agent项目级记忆方案.md) · [Pi Agent 能力追踪](./2026-12-07-Pi-Agent常用能力对比与版本追踪.md) · [Magpie 与 CC Switch 对比](./2026-11-17-Magpie与CC-Switch对比.md)
