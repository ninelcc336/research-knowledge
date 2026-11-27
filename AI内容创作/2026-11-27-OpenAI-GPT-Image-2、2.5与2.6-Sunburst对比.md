---
title: "OpenAI GPT Image 2、2.5 Sunburst 与 2.6 Sunburst 对比"
date: 2026-11-27
category: "AI内容创作"
tags:
  - OpenAI
  - 图像生成
  - AI图像编辑
  - 模型评测
  - API
---

# OpenAI GPT Image 2、2.5 Sunburst 与 2.6 Sunburst 对比

调研日期为 **2026-11-27**。依据 OpenAI 公开模型文档、更新日志、价格表和 Artificial Analysis 的用户偏好盲评。榜单数据为当日快照，本次未调用付费 API 自行生图。

## 三款模型的区别

**新项目直接接 OpenAI 的 Image API，优先试 2.6 Sunburst。** 它支持单独调节生成前的规划程度，还能生成可编辑 SVG 和动图 GIF。在查到的文生图盲评中，2.6 Sunburst 领先 2.5 Sunburst。已经用 Responses API 做对话式改图的项目，2.5 Sunburst 有明确的官方接入示例。旧款 GPT Image 2 已弃用，计划于 **2027-02-10** 关闭。 [图像生成指南](https://developers.openai.com/api/docs/guides/image-generation#gpt-image-26) · [弃用清单](https://developers.openai.com/api/docs/deprecations) · [文生图盲评](https://artificialanalysis.ai/image/leaderboard/text-to-image)

| 对比项 | GPT Image 2 | GPT-Image-2.5 Sunburst | GPT-Image-2.6 Sunburst |
| --- | --- | --- | --- |
| OpenAI API 模型 ID | `gpt-image-2` | `gpt-image-2.5-sunburst` | `gpt-image-2.6-sunburst` |
| API 发布日期 | 2026-04-21 | 2026-09-08 | 2026-11-04 |
| 官方定位 | 高质量生成与编辑，支持灵活尺寸，参考图自动以高保真处理 | 面向精细编辑，新增 `xhigh`、`max` 渲染档位 | 面向复杂构图和细节编辑，增加 `complexity`、SVG 和 GIF |
| 显式渲染质量 `quality` | `low`、`medium`、`high` | 同左，再加 `xhigh`、`max` | 生图指南列出与 2.5 相同的档位。接口参考对高档位的说明见下文 |
| 图像输出 | PNG、JPEG、WebP。透明背景为预览功能 | PNG、JPEG、WebP，支持透明背景 | PNG、JPEG、WebP，支持透明背景。另支持 SVG 与 GIF |
| 固定模型版本 | `gpt-image-2-2026-04-21`，与主 ID 同时弃用 | 可明确指定 `gpt-image-2.5-sunburst-2026-09-08` | 模型页目前仅列主 ID |
| 批处理 | 模型卡列为支持 Batch | 模型卡列为支持 Batch | 集中价格表列有 Batch 费率，模型卡的端点表没有列 Batch |

[API 更新日志](https://developers.openai.com/api/docs/changelog) · [GPT Image 2](https://developers.openai.com/api/docs/models/gpt-image-2) · [2.5 Sunburst](https://developers.openai.com/api/docs/models/gpt-image-2.5-sunburst) · [2.6 Sunburst](https://developers.openai.com/api/docs/models/gpt-image-2.6-sunburst) · [生图指南](https://developers.openai.com/api/docs/guides/image-generation#customize-image-output) · [价格表](https://developers.openai.com/api/docs/pricing#image-generation)

`image-2` 在本文按旧款 `gpt-image-2` 的简称理解。OpenAI 官方案例中的 API ID 是 `gpt-image-2`，同日发布的 ChatGPT 产品称为 **ChatGPT Images 2.0**。如果 `image-2` 来自第三方平台的菜单，实际后端由该平台的模型映射决定。ChatGPT 更新日志使用 **ChatGPT Images 2.5** 和 **2.6** 这样的产品名，未注明各入口对应哪个 API 变体。 [2.0 发布公告](https://openai.com/index/introducing-chatgpt-images-2-0/) · [API 模型目录](https://developers.openai.com/api/docs/models) · [ChatGPT 更新日志](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)

## 规划、局部编辑与输出格式

- **可调规划程度。** `complexity` 可设 `low`、`medium`、`high`，Image API 中省略时默认 `high`。`quality` 控制渲染质量。只改商品图背景时可以试 `low`，密集文字、多对象位置关系或复杂海报版式可以试 `high`。官方提示更高的规划程度可能增加耗时，也可能让局部编辑改到额外内容。 [复杂度说明与三档样图](https://developers.openai.com/api/docs/guides/image-generation#gpt-image-26)
- **圈选改图两代都有。** 2.5 和 2.6 都可在 `/v1/images/edits` 上传独立的同尺寸透明 PNG 标注层，用 `markup` 传圈、箭头或草图，再在提示词写清要改什么。一个请求只能选用 `markup` 或 `mask`。 [标注编辑指南](https://developers.openai.com/api/docs/guides/image-generation#guide-an-edit-with-markup)
- **可编辑 SVG。** 从 `/v1/images/generations` 请求 `output_format: "svg"`、`n: 1`，API 先生成参考图，再由模型制作包含可编辑路径的 SVG。适合图标、插画和标志，需要项目权限，实际账单另含 SVG 制作模型的费用。 [SVG 指南](https://developers.openai.com/api/docs/guides/image-generation#generate-svg-output) · [编辑接口参考](https://developers.openai.com/api/reference/resources/images/methods/edit)
- **短循环 GIF。** 从生成或编辑接口请求 `output_format: "gif"`，支持 2 至 16 帧、可设置帧延迟、可从静态参考图出发。接口参考将此功能标为需要对应模型的预览权限。 [GIF 指南](https://developers.openai.com/api/docs/guides/image-generation#generate-animated-gif-output) · [生成接口参考](https://developers.openai.com/api/reference/resources/images/methods/generate)

**4K 三代都有。** 官方指南给三代都列了自定义尺寸，最大可到 3840 × 2160 或对应竖幅，受边长、像素总数和宽高比约束。生成接口参考将 GPT Image 2 和 2.5 超过 2560 × 1440 的尺寸列为实验性。 [图像尺寸指南](https://developers.openai.com/api/docs/guides/image-generation#size-and-quality-options) · [旧版尺寸规格](https://developers.openai.com/api/docs/guides/image-generation#earlier-gpt-image-models) · [生成接口参考](https://developers.openai.com/api/reference/resources/images/methods/generate)

## 画质与编辑的公开盲评

Artificial Analysis 通过用户偏好对战计算 Elo。表中为 **2026-11-27** 查到的分数，区间为榜单给出的 95% 置信区间。测试通过 OpenAI Images API 生成，两款 Sunburst 用 `max`，GPT Image 2 用 `high`，各自采用榜单选用的高档设置。 [文生图榜](https://artificialanalysis.ai/image/leaderboard/text-to-image) · [图像编辑榜](https://artificialanalysis.ai/image/leaderboard/editing)

| 模型 | 文生图 Elo | 图像编辑 Elo |
| --- | ---: | ---: |
| GPT Image 2（high） | 1196（1185–1207） | 1140（1128–1152） |
| 2.5 Sunburst（max） | 1230（1220–1240） | 1201（1190–1212） |
| 2.6 Sunburst（max） | 1264（1250–1278） | 1212（1199–1225） |

2.6 在该文生图榜比 2.5 高 34 Elo。编辑榜上两代高于旧款，2.6 比 2.5 高 11 Elo，区间重叠，两代的编辑差距仍有不确定性。榜单衡量题集中的整体偏好，中文小字、换背景后保住包装文字或人物服装、速度与返工成本还要结合具体素材判断。ChatGPT 产品更新日志称 2.6 更快且更擅长保留编辑细节，本次未获得三款 API 在相同分辨率和质量下的可比延迟数据。 [文生图榜](https://artificialanalysis.ai/image/leaderboard/text-to-image) · [图像编辑榜](https://artificialanalysis.ai/image/leaderboard/editing) · [ChatGPT 更新日志](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)

## 价格与接入差异

三款在 OpenAI 标准费率下均为 **每百万文本输入 token 5 美元、图像输入 8 美元、图像输出 30 美元**。单张费用随尺寸、质量和实际 token 用量变化。旧款和 2.5 的缓存输入折扣只适用于 Responses 的图像工具。2.6 的 `complexity` 与 2.5、2.6 的标注编辑没有独立附加费。 [OpenAI 价格表](https://developers.openai.com/api/docs/pricing#image-generation) · [成本指南](https://developers.openai.com/api/docs/guides/image-generation#cost-and-latency)

- **直接生成和改图。** 三款都列在 Image API 的 `/v1/images/generations` 与 `/v1/images/edits`。旧款迁移时可先用现有 PNG/JPEG/WebP 请求验证 2.6 的尺寸、质量和参考图保真度。 [生成接口](https://developers.openai.com/api/reference/resources/images/methods/generate) · [编辑接口](https://developers.openai.com/api/reference/resources/images/methods/edit)
- **对话内多轮改图。** Responses 的顶层 `model` 用支持图像工具的主模型，图像版本填在 `tools[].model`。2.5 有官方用法示例，Responses 接口参考也把旧款和 2.6 列入该工具的模型参数。三个图像模型卡端点表均将直接充当 `/v1/responses` 模型列为不支持。2.6 的发布日志与功能指南主推 Image API，本次未实测通过 Responses 调用 2.6。 [生图指南](https://developers.openai.com/api/docs/guides/image-generation) · [Responses 接口参考](https://developers.openai.com/api/reference/resources/responses/methods/create.md) · [API 更新日志](https://developers.openai.com/api/docs/changelog)
- **官方文档对 2.6 的质量档位说明不一致。** 生图指南和成本计算器列出 2.6 的 `xhigh` 和 `max`，Artificial Analysis 记录通过 Images API 用 `max` 测了文生图。生成、编辑和 Responses 的参数说明只明确点名 2.5 支持这两档。若业务依赖这两个值，按项目实际使用的端点核验。 [图像质量与成本计算器](https://developers.openai.com/api/docs/guides/image-generation#calculating-costs) · [编辑接口](https://developers.openai.com/api/reference/resources/images/methods/edit) · [文生图榜](https://artificialanalysis.ai/image/leaderboard/text-to-image)
