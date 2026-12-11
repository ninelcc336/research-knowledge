---
title: "Claude Opus 5.5、GPT 与 Gemini 前端审美及提示词效果"
date: 2026-11-27
category: "Agent工程"
tags:
  - 模型评测
  - 前端设计
  - 提示词
  - 设计系统
  - 视觉评审
---

# Claude Opus 5.5、GPT 与 Gemini 前端审美及提示词效果

实质核查日期为 **2026-11-27**。范围是模型或编程 Agent 生成的可运行网页，重点看单轮页面、完整前端应用和设计提示带来的变化。

## 结论

**GPT 和 Gemini 都能做出与 Opus 5.5 同一水平的单页作品。在两个公开 HTML 榜中，两家的部分配置已经排在 Opus 5.5 前面。** Opus 5.5 在两个平台的多文件或 React 榜表现更强，所以把这个结论扩大到复杂应用的默认交付质量，证据会变弱。榜单评的是用户对运行成品的综合偏好，视觉、功能和可用性都可能影响投票。 [DesignArena 单轮榜][da-html] · [DesignArena Agent 榜][da-agent] · [Arena WebDev 数据][arena-data] · [Arena 评法][arena-method]

**具体的设计输入能改善成品，但现有证据不足以断言「给足文字就能稳定追平」。** 公开材料分别支持三件事：部分 GPT 和 Gemini 单页本来就能竞争，提供与题目匹配的设计规则能改善部分模型的成品，提供目标截图和原文能帮助部分模型做视觉还原。仍缺一组覆盖这三家当前版本、统一工具和预算、同一批题做短提示与详细提示切换的重复盲评。 [WebViSE 论文][webvise] · [Design2Code 论文][design2code] · [单题 Skill 对照][ui-code]

## 人类盲评里谁更强

表格为本次核查的快照，括号为榜内名次。每列仅列出相关配置，实际参赛版本和推理档位以各榜为准。不同平台或赛道的分数各自在本列解释。 [DesignArena 方法][da-method] · [Arena WebDev 数据][arena-data]

| 赛道与数据日期 | Claude Opus 5.5 | GPT | Gemini |
| --- | ---: | --- | --- |
| DesignArena 单轮 Text-to-HTML 总榜，11 月 27 日 | 1443（第 6） | GPT-6.2 Sol 1463（第 1），Astra 1448（第 4） | Gemini 4 Neon 1434（第 8），Carbon 1433（第 9） |
| DesignArena Landing Page 子类，11 月 27 日 | 1408（第 9） | GPT-6.2 Sol 1463（第 1），Astra 1459（第 2） | Gemini 4 Carbon 1436（第 3），Neon 1381（第 13） |
| DesignArena 前端 Agent，多文件与多轮，11 月 27 日 | 1311（第 1） | GPT-6 Astra xhigh 1291（第 3） | Gemini 4 Argon 1294（第 2） |
| Arena WebDev HTML，11 月 23 日 | Max 1764.5（第 8） | GPT-6.2 Sol Max 1851.0（第 1），Astra Max 1849.1（第 2） | Gemini 4 Neon xHigh 1805.0（第 3），Carbon High 1770.9（第 7） |
| Arena WebDev React，11 月 23 日 | Max 1873.8（第 2） | GPT-6.2 Astra Max 1764.4（第 9），Sol Max 1762.6（第 10） | Gemini 4 Carbon High 1793.1（第 4），Neon xHigh 1787.2（第 5） |

- **单页和复杂应用的排序会翻转。** Arena 的 HTML 子榜里，GPT-6.2 Sol Max 与 Opus 5.5 Max 各有 384、334 票，公开区间分别为 1814.0–1888.1、1728.0–1801.0。Gemini 4 Neon xHigh 的 1769.7–1840.2 与 Opus 区间部分重叠。React 子榜中 Opus 有 3,468 票，分数和区间均高于上述 GPT 与 Gemini 配置。两个子榜的题型和样本有差别。 [Arena 官方数据浏览器][arena-data]
- **设计细分会改变结果。** DesignArena 的 Carbon 在总榜略落后 Opus，却在 Landing Page 子类领先。该子类 Carbon、Opus 分别有 249、535 场对战，GPT-6.2 Sol 为 116 场。这里的排名支持「这类任务上有竞争力」，适合结合具体样品判断。DesignArena 公布的总胜率汇总各模型遇到的对手。 [DesignArena 单轮榜][da-html] · [DesignArena 方法][da-method]
- **审美还包括题材之间的变化。** Kombai 的 Design Creativity Bench 把设计差异度、跨产品题材的变化和需求符合度作为单独指标。论文表中 GPT-6 Astra 总分 65.47、Gemini 3.8 Flash 60.60、Opus 5.5 51.00。Gemini 的跨题材变化指标高于这两款模型，Opus 的需求符合度略高。这个基准评价设计多样性与合题程度，可以和真人偏好互补。 [论文][creativity] · [原始分数表][creativity-scores]

公开对战用的是用户实际提交的提示，包含简短要求，也包含写明字体、色板、首屏布局和动效的长需求。两个榜都没有按提示词信息量给出这几款模型的分层胜率，因此无法用榜单估算「一句话首稿」的胜负或「再加一段提示」的收益。 [DesignArena 方法][da-method] · [Arena 对战数据与评法][arena-interaction]

## 增加设计要求的实证

| 证据 | 观察 | 能回答的问题 |
| --- | --- | --- |
| [WebViSE 论文][webvise]，同模型有无检索的设计 Skill | 在 GPT-5.6 Sol Standard 上，Cookie-Bench 审美从 91.13 升到 92.32，WebGen-Bench 的功能准确率从 46.29% 到 51.24%。作者报告七个被测模型加指导后都赢得了更多盲选。随机选 Skill 的对照在 Opus 5 和 Qwen3.8-27B 上使多项指标下降，Kimi K3 加检索指导后审美分也有所下降。 | 和任务相关的设计指导有可测收益。所用模型与指导是限定条件，研究未包含本次 GPT-6.2、Gemini 4 和 Opus 5.5 的三方对照。 |
| [T3 Code skins gallery 同题改版][ui-code] | 同一份现有页面和任务要求，同一模型各跑一次有或无 Anthropic `frontend-design` Skill。浏览器对看发现，GPT-6 Astra 加 Skill 后缩短首屏标题，将皮肤预览和主题切换放入首屏核心。无 Skill 时也已有完整的首屏概念。Opus 5.5 的两版分别用了暗底衬线标题和深灰底粗体标题，视觉取舍同样明显变化。 | 一份设计指导能改变 GPT 和 Opus 的构图、层级与文案。这里只覆盖一道已有页面改版题和每条件单次输出，GPT 与 Claude 使用不同客户端，未纳入 Gemini。 [Astra 成品][ui-astra] · [Opus 成品][ui-opus] · [Sol 成品][ui-sol] |
| [Design2Code 论文][design2code]，截图转代码 | 对 484 个真实网页测试。给参考截图再补上页面原文，改善了大部分被测老版本模型的元素匹配和文字相似度。把目标图与当前渲染图一起给模型自修，对 GPT-4V 有收益，对当时的 Gemini Pro Vision 没进一步改善。 | 清楚的输入能减少猜测，靠截图自我修正的效果随模型而变。指标主要是还原度。 |
| [两轮中文同题网页][fomoxx] | 单轮完整 HTML，指定内容与禁止项，把视觉风格留给模型决定。作者在雨夜甜品店题里把 GPT-6 Pro、GPT-6 Astra 和 Gemini 3.8 Flash IDE 都评为上游。Gemini 3.8 Flash 在 Antigravity IDE 与 CLI 的作品完成度有可见差别。 | 提供清楚的题目和边界，也能做出风格鲜明的作品。是作者评审，使用不同客户端，Claude 样本是 Opus 4.6 和 Sonnet 4.6。 [GPT 成品][rain-gpt] · [Gemini 成品][rain-gemini] |

把「能做出一份」和「次次省心」分别看。品牌页、作品集、已有设计系统下的产品页面，结果容易通过明确的视觉目标收敛。空白起稿时，模型需要自己决定主视觉、信息顺序和取舍，参考图只能减少其中一部分自由度。多页产品还需要维持组件一致性、复杂状态和响应式，HTML 榜也无法替代这类验证。

## 给 GPT 和 Gemini 的设计输入

从页面最重要的决策开始。用一段明确的 brief 指定受众、主动作、首屏主角和内容优先级。有品牌规范时给正式文案、组件或 `DESIGN.md`。给参考图时逐张说明借哪一项，例如图 A 的留白节奏、图 B 的标题和正文字号反差。已有项目先读实际组件，再用同一套规则实现。Anthropic 的公开设计 Skill 同样强调从具体题材提取视觉方向、明确排版并截图自查。Google Stitch 支持用 `DESIGN.md` 在工具之间传递设计规则。 [Anthropic 前端设计 Skill][anthropic-skill] · [Google Stitch 与 DESIGN.md][stitch]

以品牌首屏为例，下面两份输入可在同题中配对。两份共用页面内容、素材和交付要求。第二份只增加文字设计方向，如果再加参考图，可以单独作为下一组。

**基础需求**

> 为卖手冲咖啡器具的独立品牌「北窗」做中文首页。用户主要是刚开始手冲的消费者，主按钮为「看入门套装」。页面包括首屏、三件器具、一段冲煮指南和售后。使用给定文案与同一套产品图，交可运行的页面，同时适配 1440px 桌面和 390px 手机。

**详细设计要求，追加在基础需求后**

> 视觉取向是纸质器物目录。桌面首屏左右分栏，左侧放中文标题、一句用途说明和主按钮，右侧让提供的细口壶照片成为最大元素。正文用暖白背景和深墨色，陶土色用于主按钮和少量状态提示。中文标题用宋体风格，正文与界面标签用无衬线。第二屏用一张醒目的套装图和两条紧凑说明组织内容，逐个显示器具的名称、用途和价格。移动端先给商品是什么和去哪里买，再显示产品图。只给商品预览和按钮状态加轻微动效。信息用字号、留白和对齐区分。验收时检查手机端主按钮是否清楚、器具照片是否保留壶嘴、页面是否横向滚动。

在实际交付中，第一轮之后把浏览器截图和指向具体区域的反馈一起给模型，例如「390px 上标题压成四行，主按钮掉出首屏。压缩标题栏纵向空白，图的位置可以下移」。这一步可以用来修版，也可以作为独立条件测量迭代收益。

## 如何验证提示能否填平差距

用品牌落地页、带筛选的工具页、已有 React 页面改版三种任务。每个模型都跑基础需求和基础需求加详细文字设计要求，统一版本、素材、字体、视口、工具权限和可用预算。要看参考图和截图反馈的贡献，再分别增加一组，每次只改变一项。必须使用各家原生 Agent 时，记录各客户端与推理档位，结果按完整工具组合解释。题目可以取自现有评测目录。 [仓库题源](./2026-11-22-模型前端审美与多媒体创作能力评测.md)

匿名随机展示桌面和手机截图，先评构图、排版、品牌辨识度和视觉一致性，再实际点开看核心交互。每组保留首稿与失败作品。不同模型的强提示版本与 Opus 短提示比较，回答「用额外指导能否替代」；三家都用详细提示再比较，回答「得到同等设计输入谁表现更好」；同一模型的强弱提示互比，回答「提示对它有多少帮助」。接近的结果追加重复运行，并记录达到同一质量所用时间与改稿次数。

本次核查了公开榜单、方法说明、论文数据和社区网页，在浏览器并排查看了三款模型的 T3 成品。本次没有新跑三家模型的同题生成。公开资料足以回答单页作品能否做到同一水平，稳定性与纯文字提示的增益仍需配对运行验证。

[da-html]: https://www.designarena.ai/leaderboard/code
[da-agent]: https://www.designarena.ai/leaderboard?section=website&board=webapps
[da-method]: https://www.designarena.ai/about
[arena-data]: https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset/viewer/webdev/latest
[arena-method]: https://arena.ai/blog/code-arena
[arena-interaction]: https://arena.ai/blog/interaction-as-a-judge
[creativity]: https://arxiv.org/abs/2610.11539
[creativity-scores]: https://github.com/kombai-io/design-creativity-bench/blob/main/data/reference/paper_scores.csv
[webvise]: https://arxiv.org/html/2610.33929
[design2code]: https://arxiv.org/html/2403.03163
[ui-code]: https://github.com/shrikantkalar023/ui-bench
[ui-astra]: https://ui-bench-iota.vercel.app/#test=t3skins-gallery&model=astra&skill=on&compare=1
[ui-opus]: https://ui-bench-iota.vercel.app/#test=t3skins-gallery&model=opus-5-5&skill=on&compare=1
[ui-sol]: https://ui-bench-iota.vercel.app/#test=t3skins-gallery&model=sol&skill=on&compare=1
[fomoxx]: https://fomoxx.com/posts/ai-frontend-design-experiments/
[rain-gpt]: https://demo.fomoxx.com/ai-frontend-design-experiments/r2/x25d2dbc2f895.html
[rain-gemini]: https://demo.fomoxx.com/ai-frontend-design-experiments/r2/x14471ae2ea59.html
[anthropic-skill]: https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md
[stitch]: https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-ai-ui-design/
