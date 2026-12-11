---
title: "Stickman Video Director 火柴人视频制作流程"
date: 2026-12-08
category: "AI内容创作"
tags:
  - Agent Skills
  - 代码视频
  - 火柴人动画
  - FFmpeg
  - TTS
---

# Stickman Video Director 火柴人视频制作流程

调研日期为 **2026-12-08**。核查 GitHub `main` 的 `c1f4dc68`，范围包括 Skill 入口、模式约定、B 模式渲染源码及选用的外部服务。 [核查提交](https://github.com/kaomei/stickman-video-director/commit/c1f4dc68acae595e3858e1a70303513b7ba74339)

本次更新补查安装和项目结构、A1–A9 / B1–B9 的实现差异、声音与验收流程，并在 Windows 上跑通了 B1 的两秒本地预览。文中的中文分镜用于解释工作流。

## 结论

Stickman Video Director 是一套给 Codex、Claude Code 等 Agent 使用的制片 Skill。用户给它选题、文章、链接或脚本，再指定画风和比例。Agent 读取 `SKILL.md` 和对应画风的指南，负责写稿、拆镜头、准备素材并调用工具。A 和 B 共用这个入口，关键区别在于谁生成动态画面。 [项目说明](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/README.zh-CN.md#L138) · [Skill 入口](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/SKILL.md)

| 模式 | 动态画面怎么来 | 交付 |
| --- | --- | --- |
| A · 模型引擎 | Agent 写分镜和逐镜提示词，Google Flow 等外部视频模型生成片段，Agent 再按成片节奏截取、拼接和混音。 | 可交付分镜和提示词。具备生成和剪辑条件时，可交付 MP4。 |
| B · 代码引擎 | Agent 准备或绘制角色、道具、背景等素材，再用关键帧、姿态替换、分层运镜或笔画时序做动画，由本地工具逐帧合成。 | 项目素材、可修改的配置或场景代码、预览和 MP4。B1–B4 还写出 SRT、VTT 和渲染报告。 |

## 安装之后，Agent 实际拿到了什么

包名为 `directing-stickman-videos`，Codex 展示名为 Stickman Video Director。`SKILL.md` 是任务入口。Agent 确认模式和画风后，读取 `references/` 中该画风的制作手册和验收标准，查看 `assets/` 中相应参考素材，再按需调用 `scripts/` 中的渲染、配音、对齐或审看工具。`examples/` 保存了 B1、B5、B8 等样例。新项目有自己的稿件、素材、配置和输出目录，方便持续修改。 [Skill 入口](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/SKILL.md) · [Codex 展示配置](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/agents/openai.yaml) · [安装后工作流](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/b-style-installed-workflow.md)

```sh
npx skills add kaomei/stickman-video-director --skill directing-stickman-videos
```

上游安装器需要 Node.js/npm 和 Git，会让你选择宿主和安装范围。仓库包含展示媒体，克隆超时时可按安装文档用 Git 稀疏检出，只取 Skill 目录及仓库顶层文件。安装后可在 Codex 中用 `$directing-stickman-videos` 提交任务，提供来源、目标观众、时长、比例、风格和旁白语言。对话语言与成片语言分别设置。 [安装与排障](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/installation-troubleshooting.md) · [首次使用指南](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/getting-started.md)

```text
使用 $directing-stickman-videos，以「为什么越想专注越容易刷手机」为题，
做一条 45 秒中文竖屏解说。选 B1 极简线稿，旁白用我提供的录音。
先写出 45 秒旁白稿和分镜，并标出前 15 秒每句话对应的画面动作与音效。
录音到位后，先渲染前 15 秒有声样片，附工程和字幕。
```

## A 模式如何出片

1. **做分镜。** Agent 把文稿整理成动作、景别、镜头运动、声音和连贯性说明，按画风指南固定角色外貌与画法。每段提示词独立可用，关键角色和画风描述会重复写入。 [分镜与执行流程](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/mode-execution-boundaries.md#a-unified-workflow)
2. **生成代表镜头。** 可以拿提示词自己生成。若由 Agent 出片，仓库推荐通过宿主浏览器用 Google Flow，先低分辨率试几个代表镜头，再按选定模型、分辨率和额度制作。参考图可以提供角色或画风约束。A8 的连续动作还可以取上一段保留区间的末帧，作为下一段首帧。 [A 模式画面与衔接](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/a-production-and-review.md) · [A8 指南](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/a8-production-guide.md)
3. **剪成完整视频。** 模型产出的片段可以截短、拆开或重排。旁白、对白、配乐和音效按成片时间线组织，剪完再看动作和镜头衔接、复核最终字幕和混音。 [剪辑与审看](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/a-production-and-review.md) · [声音时间线](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/a-audio-timeline-and-review.md)

当前提交有 APIMart 的生图脚本，以及经 APIMart 使用 Gemini Omni、经 DeepTime 使用 Seedance 等模型的接入说明。APIMart 生图脚本会提交参考图、轮询异步任务并可选抠出外部背景。视频服务可用性与实际费用取决于所选平台和账号。 [生图适配器](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/scripts/apimart-image.mjs) · [外部服务](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/recommended-api-providers.md)

一份逐段提示词通常有两类信息。**重复信息**是角色体态、服饰、线条、画风，有原生对白时还可能包括固定声音描述。**逐镜变化的信息**是场地、动作顺序、道具状态和相机。人物参考图约束长相，当作生成首帧的图还固定了开场构图和姿势。A 会把模型生成的源片段与实际使用的时间范围分开记，接不上时可以重做受影响的片段或调整切点。 [A1 提示词结构](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/a1-prompt-structure.md) · [参考图和首帧](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/a-production-and-review.md#reference-images-and-first-frames)

### A1–A9 画风

| 编号 | 画风与画面特征 |
| --- | --- |
| A1 | 经典黑白。清一色黑底或白底，线条人物与少量强调色表现抽象概念。 |
| A2 | 现代潮酷。红帽黄衫角色，有科技演示与全彩叙事两条子风格。 |
| A3 | 史前洞穴。粗墨线、壁画质感和夸张反应，适合讽刺或寓言。 |
| A4 | 治愈故事。用日常环境、柔和光和细微动作推进人物关系。 |
| A5 | 历史卡通。固定人物画法，按时代更换服饰、道具和场所。 |
| A6 | 暖金暗影。暖金光与深阴影，有独立的参考、Gemini Puck 旁白和后期约定。 |
| A7 | 橡皮管动画。复古手绘布景，靠有弹性的肢体动作表现喜剧节奏。 |
| A8 | 吉卜力画风。明亮手绘环境，可用上一段的末帧衔接同场连续动作。 |
| A9 | 方块沙盒。重点是机关互动，保持物体状态与动作结果在切镜前后连贯。 |

[画风选择表](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/style-selection.md#a--model-engine) · [公开 A 模式样片](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/README.zh-CN.md#a-styles)

## B 模式如何出片

1. **先拿到旁白。** 可以用已有录音或 Agent 能调用的 TTS。用音频实测时长和词级时间戳排镜头，再按语义和实际停顿合并字幕。内置 `captions` 读取已有时间戳，仓库另有可选 Whisper 对齐脚本。 [旁白驱动流程](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/autopilot.md#voice-led-production) · [字幕分组源码](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/scripts/autopilot-core.mjs#L237) · [Whisper 对齐脚本](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/scripts/align_captions.py)
2. **把画面写进项目。** B1–B4 的 `project.json` 记录旁白、字幕、镜头起止、图层和声音提示。以“灯泡亮起”为例，火柴人姿势、灯泡和箭头可以是三个不同的图层。Agent 给灯泡设置起止位置和透明度，再安排角色换姿态和音效出现的时刻。图片内容由事先准备的素材决定，动作由关键帧或代码决定。 [配置示例](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/autopilot-runtime.md#manifest-v1)
3. **逐帧绘制并编码。** B1–B4 使用 Node.js 和 `@napi-rs/canvas` 计算每帧并绘制素材、线条和字幕，把 RGBA 原始帧传给 FFmpeg，按镜头编码为 H.264。随后拼接片段，按时间混入原速旁白、背景声、音乐和音效，输出含 AAC 音轨的 MP4。镜头缓存按内容和关联素材计算，修某个镜头时可以复用其他镜头的已编码片段。 [绘制与编码源码](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/scripts/autopilot-render.mjs#L253) · [镜头缓存与混音](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/scripts/autopilot-render.mjs#L327)
4. **先看有声样片，再做全片。** 通用流程先交约 20 秒样片，具体范围按项目和画风调整。B1–B4 的 CLI 提供 `validate`、`preview`、`approve` 和 `render`。全片渲染会查验样片批准记录及对应素材，成片仍要检查动作是否读得懂、字幕是否对齐以及声音是否合适。 [命令与产物](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/autopilot-runtime.md#commands) · [CLI 实现](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/scripts/autopilot.mjs#L129)

### B1–B9 用什么方式让画面动起来

| 画风 | 实现 |
| --- | --- |
| B1 极简线稿 | 共用 JSON 渲染器。近白网格、三姿势角色图集、线条和图标可分层调度。 |
| B2 彩色手绘 | 共用 JSON 渲染器。为每个故事做彩色场景、角色及道具图层，用纸面标签显示字幕。 |
| B3 复古电视 | 共用 JSON 渲染器，多了图层组、路径与简单几何形状。图形可跟随对象，电视质感来自发光和扫描线等处理。 |
| B4 求生短剧 | 共用 JSON 渲染器。故事插画配动作、灯光、揭示图层和专用开场排版。镜头和主画面状态都有三秒上限，换字幕或轻微推拉只算辅助变化。默认旁白约定为 Brian。 |
| B5 角色解说 | 独立 JS 渲染路线。左侧舞台演示概念，右下角的固定讲解员提供身份识别。新工程带绘图、完整姿势和动作交接工具，字幕框可容纳最多三行。 |
| B6 动感 Meme | 独立分层绘景路线。有角色部位绑定、手脚接触、遮挡关系和相机空间工具，适合夸张反应和动作笑点。 |
| B7 像素剧场 | 项目内代码画离散像素角色和场景，配套像素绘制和结尾辅助函数，可用程序绘制素材。 |
| B8 希腊神话 | 专用 Python 合成器。先给场景、角色和接触动作画提案板，再绘制完整姿势。通过整姿绘图的切换、分层和有限运镜保持角色与道具的接触关系。 |
| B9 白板图解 | 项目内渲染器读取可编辑的笔画和事件时序，画出逐笔出现、改字、拖动和对齐。仓库提供参考版本和检查脚本，新故事的笔画渲染代码由 Agent 编写。 |

[B1–B6 安装后工作流](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/b-style-installed-workflow.md) · [B7 像素剧场](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/b7-pixel-theater.md) · [B8 专用流程](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/b8-installed-workflow.md) · [B9 白板](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/b9-live-sketch.md) · [公开 B 模式样片](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/README.zh-CN.md#b-styles)

### Rick’s Clips 风格对应 B6

仓库明确署名 @RicksClips3000 为 B6「动感 Meme 风」的灵感来源。新项目以 9:16 的《卖掉埃菲尔铁塔的人》V44 为主要画风与动作标准，《90 年代香港 · 菠萝包与街机》V90 提供可编辑的横屏工程参考。前者适合看人物比例、线条、表情和节奏，后者适合看分层、绑定与遮挡怎么实现。 [B6 样片与署名](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/README.zh-CN.md#b6) · [参考版本说明](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/b6-dynamic-meme.md#reference-hierarchy-and-honest-capability)

新故事按镜头制作手绘角色、表情、道具和前中后景，再由 Agent 用自带工具绑定手脚、编排交接与反应、设置跟拍和视差，并在本地渲染。生图服务可用于制作分层静态素材，动画本身由代码驱动。B6 文档要求先做 5–10 秒有代表性的动作段，检查手与道具的接触、表情、遮挡和镜头节奏后再扩到全片。中文竖屏需另设支持汉字的字幕方案。这里的可行性依据仓库工作流和样例工程，本机实测范围为 B1。 [B6 制作流程](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/b6-installed-production.md#what-the-agent-must-produce)

### 旁白、动作、字幕和效果声使用同一条时间线

以「越想专注越容易刷手机」为演示。假设录音后得到下表时间，Agent 会把每句旁白对应的事件写进镜头，录音变化后按实际语音重新定位。B1–B4 的 `shots[].start/end`、`captions[].start/end` 和 `sfx[].time` 使用全片秒数，`layers[].keys[].t` 使用镜头内秒数。关键帧可以控制坐标、宽度、旋转角、透明度、进度，渲染器在关键帧之间插值。 [时间字段与图层结构](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/autopilot-runtime.md#manifest-v1)

| 时间 | 旁白 | B1 画面和声音 |
| --- | --- | --- |
| 0–4 秒 | “你刚准备专注，手机为什么就亮了？” | 先画人和纸，旁白念到“手机”时，屏幕亮起，手停在纸上，提示声和屏幕同拍。 |
| 4–9 秒 | “它比眼前的工作更快给你一个反馈。” | 手机侧迅速出现一枚反馈标记，纸侧的进度条仍在起点，两个状态的时间差让观点可见。 |
| 9–15 秒 | “先把手机翻面，再把任务缩成一个小动作。” | 翻面时屏幕消失，注意力回到纸上，待办卡变成“写第一句”，落笔时加轻微纸笔声。 |

A4 可以用同一主题拍成日常短故事，例如先做手指停在纸上的灯下近景，再做手机翻面的动作镜头，最后用落笔接上表情反应。每条生成提示带同一角色描述，剪辑只保留推动故事的动作。B9 则适合把两个反馈速度画在同一块白板上，再拖动标签、划掉干扰项，笔画本身承担解释。

### 渲染、创意审看和用户确认

- **CLI 只负责可执行的工序。** B1 的 `init` 建出画幅、帧率和空配置，`validate` 核对文件、镜头覆盖、字幕、音频以及部分风格约束。Agent 负责把素材和动作填进去。图片生成可经适配器或宿主工具，渲染器读取本地文件。 [CLI 初始化](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/scripts/autopilot.mjs#L47) · [运行时命令](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/autopilot-runtime.md#commands)
- **样片范围是可独立交付的片段。** B1–B4 的 `preview --seconds 20` 可只生产开头的约定范围，后面镜头可以稍后补。系统导出关键帧、逐镜有声片段和审看模板，当前 MP4 与项目输入有哈希记录。随后按实际画面和声音审看。用户认可样片后，`approve` 写入批准记录，`render` 用它检查样片范围和主要设置。只补后半部分一般可以沿用前段批准。B5、B8 和 B9 有各自的审看步骤。 [B1–B3 审看协议](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/b1-b2-b3-reference-acceptance.md) · [全片渲染检查](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/scripts/autopilot.mjs#L129) · [B5 样片工作流](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/b5-first-preview.md)
- **声音也是内容。** B 模式默认以可懂的原速旁白为主，按剧情设计环境底声、动作音效和音乐，并检查成片里面的字幕、音效和配乐。B1–B4 可以读本地音效，也可生成原有的 `tap`、`paper`、`pop` 等短声音。 [声音设计](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/autopilot-sound-system.md) · [交付完整性](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/b-delivery-completeness.md)
- **可按需做发布包。** 成片之后可制作封面、五个标题、描述和标签、置顶评论与发布检查单，交付供创作者自行发布。 [发布包说明](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/thumbnail-publishing-kit.md)

## 运行条件与核查范围

- **本地工具。** B1–B4 共用运行时要求 Node.js 20+、FFmpeg、FFprobe 和合适的字体。中文需要覆盖汉字的字体。横竖屏按画幅分别布置主体、安全区和字幕。 [运行时说明](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/references/autopilot-runtime.md#manifest-v1) · [依赖声明](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/skills/directing-stickman-videos/package.json)
- **费用。** Skill 采用 MIT 许可证。A 的视频模型、B 可选的生图和配音、以及宿主 Agent 各按所用服务计费。B 的本地渲染无需视频模型额度，使用现成录音与程序绘图时还可以省去对应的素材服务。 [许可证](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/LICENSE) · [项目费用说明](https://github.com/kaomei/stickman-video-director/blob/c1f4dc68acae595e3858e1a70303513b7ba74339/README.zh-CN.md#L778)
- **本机验证。** 在 Windows / Node.js 24 / FFmpeg 8.1.2 下，原版 `autopilot.mjs doctor --style B1` 通过。使用合成音轨和简单绘图执行 `validate`、`preview --seconds 2`，得到 640×360、30 fps、60 帧的 H.264 / AAC MP4，以及 SRT、VTT、联系表和逐镜审看材料。整段可解码，重复渲染日志显示该镜头缓存命中。三条合成词级时间戳经 `captions --lead 0.15` 合并成两条，在输出中整体后移了 0.15 秒。此实测覆盖 B1 技术预览，外部生成服务、真人旁白对齐、完整成片和样片观感仍待实测。
