---
title: "Google Flow、Flow Music 与 AI Studio 的 Agent 使用指南"
date: 2026-11-26
category: "AI服务"
tags:
  - Google AI Pro
  - 视频生成
  - 音乐生成
  - API
  - MCP
  - Antigravity
---

# Google Flow、Flow Music 与 AI Studio 的 Agent 使用指南

调研日期为 2026-11-26。针对已经使用 Google AI Pro 和 Antigravity（反重力）、希望只描述成品需求的 Windows 用户。已核对官方文档和候选项目的公开源码，在 Windows 验证了官方 CLI 离线请求和 StudioWright 视频、音乐命令的参数。登录后生成、扣点和下载尚未实测。 [套餐权益总览](./2026-11-26-Google-AI-Pro订阅权益与使用指南.md)

## 三种服务怎么选

| 要做的事 | 最省事的入口 | Agent 怎么接手 | 用量算在哪里 |
| --- | --- | --- | --- |
| 做一段片头、转场或产品空镜 | Flow 项目底部选 **Agent** | 自带 Agent 可以拆镜头、选生成模型、生成或编辑素材。也可由反重力通过浏览器下达指令 | 素材生成走 Flow 点数，Agent 对话有单独的每日次数。 [Flow](https://flow.google.com/) · [Flow Agent](https://support.google.com/flow/answer/17093911) |
| 给口播配一段音乐 | Flow Music 里选 **Producer**，也可用普通 Create | 用一句话写清用途、情绪、是否有人声。Producer 可以对话迭代，反重力可通过网页或 StudioWright 下达任务 | Flow Music Plus 自己的额度。 [Flow Music](https://www.flowmusic.app/) · [套餐](https://www.flowmusic.app/pricing) |
| 试结构化输出、生图、配音或做一个网页原型 | AI Studio Playground 或 Build | 原型可以从 Build 导出 ZIP 交给反重力继续改。脚本和反重力可直接使用官方 `gemini-api` CLI 或 GenAI SDK | Playground 等网页功能依账号权益。用 CLI 或 SDK 走 Gemini API 项目，按项目额度与账单计量。 [AI Studio](https://aistudio.google.com/) · [Build](https://aistudio.google.com/docs/aistudio-build-mode) · [官方 CLI](https://aistudio.google.com/docs/cli) |

截至核查日，Google 公共文档里未找到直接操作 **Flow 项目、Flow Music 项目，或从外部花它们订阅内点数**的官方 API、CLI 或 MCP。公开的 Gemini API 可以调用同系列的 Omni Flash 和 Lyria。Flow Tools 能在网页里用自然语言做可复用的工具，生成产物保存在当前项目，所用点数来自 Flow。 [API 文档索引](https://aistudio.google.com/llms.txt) · [Flow Tools](https://support.google.com/flow/answer/17104535) · [视频 API](https://aistudio.google.com/docs/video) · [音乐 API](https://aistudio.google.com/docs/music-generation)

## 直接复制给反重力

> 我需要一条 30 秒的竖屏软件介绍。受众是第一次听说这款工具的普通人。我会给你产品的三条卖点和一段真实录屏。请负责分镜、模型、镜头、时长和输出设置，直接使用我已登录的 Google Flow 和 Flow Music。
>
> 保留真实录屏里的界面。先设计两条各 6 秒的竖屏氛围镜头，只需要其中一条时就少生成一条。Flow 先用 Omni Flash 1.2、9:16、360p、每个镜头 1 个结果，视频总预算最多 15 个 Flow 点数。选中的镜头如果有 0 点的 1080p 放大选项，就用它。
>
> 在 Flow Music 做一段干净、克制的纯器乐底乐，适合中文口播，不要人声或抢耳的主旋律，只生成一首。按实际成片裁到 30 秒并做淡出。把视频、音乐和素材清单放进项目的 assets 目录，写明用了哪个网站、素材文件名和实际点数。如果页面选项或价格读不清，先给我能直接粘贴到 Flow Agent 和 Producer 的提示词。

不用先懂摄影。平时只需要告诉 Agent **给谁看、想传达什么、准备发在哪里、有什么现成素材**。以上示例默认 9:16 用于竖屏短视频。横版教程改成 16:9。Flow 的 6 秒 360p 样片按当前价目每条 6 点，两条共 12 点。画面细节不够时，选中镜头再放大或重做。 [Flow 点数](https://support.google.com/flow/answer/16526234)

### 网页里最快完成一次

1. 在 Flow 新建项目，点提示框旁的 **Agent**。直接说「给我一条 6 秒竖屏产品片头。键盘桌面特写，镜头缓慢推进，柔和晨光，无字幕和标志，360p，只生成一条」。生成成功后从项目里下载，选中后再放大。
2. 在 Flow Music 用同一个订阅账号登录，确认方案显示 Plus。打开 **Producer**，说「做一首适合作为中文软件讲解背景的纯器乐，轻柔电子氛围，轻打击乐，不加人声，主旋律简单，方便裁切和淡出」。选一个结果下载，再在剪辑里裁切。
3. 在 AI Studio 把文字脚本或转录稿拖入 Playground。先试「按时间段输出字幕和对应素材建议，字段包含 start、end、caption、broll」。如果要做一个输入脚本并整理分镜的网页工具，可在 Build 描述这个任务，再用 Code 面板导出 ZIP。 [Flow Agent 操作](https://support.google.com/flow/answer/17093911) · [Producer](https://www.flowmusic.app/) · [AI Studio Build](https://aistudio.google.com/docs/aistudio-build-mode)

## 让反重力或终端代操作网页

**少量任务优先用反重力自带浏览器。** Antigravity App 个人账号 v2.30.0 起支持侧栏浏览器，可以直接说「用浏览器打开 flow.google.com」。它有独立、可持续的登录资料。Antigravity CLI 可以通过 `/browser` 调用本机 Chrome v144+ 和 Chrome DevTools MCP，使用运行中的 Chrome profile，按提示完成连接。上传参考文件或下载成品可能触发反重力自身的界面确认。先试一句「浏览当前 Flow 项目，报告我能选的模型和画幅」，确认浏览器能读到实际页面后再交给它生成。 [Antigravity 浏览器文档](https://antigravity.google/docs/browser) · [Chrome DevTools MCP 源码](https://github.com/ChromeDevTools/chrome-devtools-mcp)

**需要反复用口令生成和下载时，StudioWright 与需求最贴合。** 它是 MIT 项目，同一套本地 CLI 和 stdio MCP 覆盖 Flow 图片、视频及 Flow Music 歌曲、纯器乐和 Producer。核查的提交用 Playwright 操作专用 Chrome profile 中的页面控件，并读取页面响应来识别任务与下载链接。这条路线依赖当前网页和页面响应格式。作者标注 Windows 11 已测试，项目仍小，实际操作优先在单条素材上验证。 [仓库与使用说明](https://github.com/umutkocak/studiowright) · [核查的源码快照](https://github.com/umutkocak/studiowright/tree/4f260a12d0e2f85d84b6258d67678d7ff79c2dfa)

安装到 Windows 后可让反重力直接调用命令。以下固定到本次核查的源码提交。登录只发生在 StudioWright 打开的本机 Chrome 窗口。

```powershell
uv tool install 'git+https://github.com/umutkocak/studiowright@4f260a12d0e2f85d84b6258d67678d7ff79c2dfa'
studiowright auth login
studiowright auth login --url https://www.flowmusic.app/
studiowright video 'Slow push-in on a mechanical keyboard, warm desk light' --model omni-flash-1.2 --aspect 9:16 --duration 6 --resolution 360p --count 1 --dry-run
studiowright music credits
```

第 4 行查询网页价目，第 5 行读音乐余额。生成实拍感镜头时，可给视频命令指定 `--max-credits 6` 和输出目录 `--out .\assets`。源码里的视频上限比较只在读到数值价目时生效，遇到未知价目应停在报价步骤。音乐命令单独记账，所核查版本的 `music create` 参数没有视频命令的 `--dry-run` 和 `--max-credits`。先读余额，只调用一次 `studiowright music create 'Minimal warm instrumental for spoken narration; no vocals' --out .\assets`。如需要 MCP，在反重力工作区的 `.agents/mcp_config.json` 将 `studiowright.exe` 的绝对路径配置为 `command`，参数为 `["mcp"]`。 [视频及音乐 CLI 源码](https://github.com/umutkocak/studiowright/blob/4f260a12d0e2f85d84b6258d67678d7ff79c2dfa/src/studiowright/cli.py) · [视频额度判断](https://github.com/umutkocak/studiowright/blob/4f260a12d0e2f85d84b6258d67678d7ff79c2dfa/src/studiowright/studio.py) · [反重力 MCP 配置](https://antigravity.google/docs/mcp)

| 也值得知道的项目 | 适用范围和取舍 |
| --- | --- |
| GTAI-1/flow-mcp | 通过本机 Chrome 点击 Flow 页面，提供 MCP 和本地控制面板。只覆盖 Flow。作者标注 Windows 有支持代码，尚未在实际 PC 上验证。 [仓库](https://github.com/GTAI-1/flow-mcp) |
| GabrielGargiuloDev/google-flow-mcp | MIT。通过 Playwright/CDP 接专用 Chrome，附 Claude Code Skill，适合只想调用 Flow 视频和图片的人。README 列举的部分 Veo 型号面临当期退役，部署时按当前页面核对可用模型。 [仓库](https://github.com/GabrielGargiuloDev/google-flow-mcp) · [Flow 模型](https://support.google.com/flow/answer/16352836) |
| dtthaison/aistudio-google-mcp | MIT。README 列出 AI Studio、Flow、Flow Music 和价格限制。依赖网站内部接口，覆盖广，页面后端改动会影响可用性。 [仓库](https://github.com/dtthaison/aistudio-google-mcp) |
| huybibi/flow-music-agent、useapi/flowmusic-api | 前者用本地扩展桥接 Flow Music 的内部接口。后者仓库提供付费托管 API 的调用示例，托管端负责调度，不等同于自托管实现。 [本地桥接](https://github.com/huybibi/flow-music-agent) · [托管服务示例](https://github.com/useapi/flowmusic-api) |

## 官方终端方案用于脚本、应用和无人值守

Google 的开源 **Gemini API CLI** 命令是 `gemini-api`。反重力负责规划和调用它。Google 另有反重力 **Gemini API 插件**，入口为 Settings → Customizations → Build with Google Plugins → Gemini API，也可用 `agy plugin install https://github.com/google-gemini/gemini-skills`。插件带官方 Skills、文档 MCP 和 API Key 工具。文档 MCP 的功能是查文档，素材生成由装好的 `gemini-api` 或 SDK 发起。 [CLI 源码与发行版](https://github.com/google-gemini/gemini-api-cli/releases) · [官方插件](https://aistudio.google.com/docs/coding-agents#gemini-api-plugin)

下面两条命令用官方 Windows x64 v0.5.0 离线验证，`--dry-run` 确认请求形状，不访问生成服务。视频的时长用 `response_format.duration`，该版本的官方视频 CLI 没有独立 `--duration` 参数。用它们实际生成时，去掉 `--dry-run` 并为对应项目配置 Google AI Studio API key 和可用账单。

```powershell
'{"response_format":{"duration":"6s"}}' | gemini-api video 'Macro shot of a mechanical keyboard, slow push-in' -m gemini-omni-1.2-flash --aspect-ratio 9:16 --resolution 360p --body '@-' --out broll.mp4 --dry-run
gemini-api music 'Minimal ambient instrumental for spoken narration, no vocals' -m lyria-3-clip-preview --out bed.mp3 --dry-run
```

Gemini API 视频优先选 **Omni 1.2 Flash**，可收参考图并按需指定 3–15 秒。Gemini API 的 Veo 3.1 Preview 已于 2026-10-22 关闭，Flow 网站仍列有 Veo 3.1 Lite。音乐用 **Lyria 3 Clip** 生成固定 30 秒，用 **Lyria 3.5** 做完整曲。当前 API 价目中 Omni 1.2 Flash 的 360p 输出约 0.023 美元/秒，Lyria 3.5 每首 0.08 美元。确认 API 项目的账单资格，符合条件的用量可用已经领取的每月 10 美元 Cloud 抵扣。 [视频模型与迁移](https://aistudio.google.com/docs/video) · [Omni 时长](https://aistudio.google.com/docs/omni#control-video-duration) · [音乐模型](https://aistudio.google.com/docs/music-generation) · [价格](https://aistudio.google.com/docs/pricing) · [开发者抵扣](https://developers.google.com/profile/help/faq#gemini-api-billing)
