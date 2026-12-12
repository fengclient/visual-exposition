# Visual Exposition

**Learning by Creating.**

*The craft of making complex ideas clear.*

A methodology-driven Agent Skill for narrative design, content-to-diagram transformation, and Tufte-inspired information design.

Visual Exposition（视觉阐释）是一套将复杂思想转化为清晰视觉表达的创作方法与 Agent Skill，适合工程复盘、技术解释、研究笔记与知识型文章。它既服务于作品生产，也服务于创作者的方法论学习。

当前主要交付形态为微信公众号 3:4 多页贴图及技术图解；叙事与图形化方法不依赖特定发布平台，但其他输出形态尚未建立完整生产与验证流程。

## 核心方法

- **Narrative Design**：选择叙事结构，组织证据与读者认知路径。
- **Content-to-Diagram**：从内容语义出发，经视觉映射选择合适的图形或文字表达。
- **Tufte-inspired Information Design**：以证据、比较、分层和直接标注为中心，采用清晰的出版物式排版。

Tufte 是信息设计的重要思想来源，而非整个方法体系的唯一来源；本项目为独立整合，并非官方 Tufte 项目。

**先提出叙事候选并与用户确认、再拆页、再选表达方式、评审图形、最后用 Tufte 信息设计排版。** 不绑定 Mermaid/UML、不强制每页画图、不采用手绘风格。

## 使用

将本目录作为一个 Agent Skill 放入所用客户端支持的 Skills 目录，或让支持读取本地文件的 Agent 先读取 `SKILL.md`。安装位置因客户端而异。可使用以下提示：

> 使用 visual-exposition Skill，将这篇文章转为 3:4 微信公众号贴图。先通过必要的提问比较叙事候选，与我确认主线后，再确认六页左右的拆解；逐页展示候选技术图形，确认后采用 Tufte-inspired 信息设计及按需边栏进行确定性制图，同时讲解叙事与图形方法，交付方法论笔记。不要手绘，不虚构数据。

从旧版迁移：本项目原名 `wechat-editorial-cards`，现统一使用 `visual-exposition`。已安装的用户请将本地 Skill 目录及调用名称同步更新为 `visual-exposition`，或按客户端支持的方式重新安装，避免保留两份重复 Skill。

原文是素材，贴图叙事可以重组。每次反馈均评估是否需要更新可复用的 Skill 规则；区分单篇修改与长期规则。

正式发布任务默认随图提供可直接使用的发布文案，按叙事、项目写作风格和目标平台灵活组织。

## Learning by Creating

默认创作与学习并行：叙事候选说明原理及取舍，逐页图形评审说明内容语义、视觉映射、图形方法和表达边界，正式交付附独立 `methodology.md`（创作者笔记，不进入发布贴图）。重复方法简述，新方法详讲，每篇提炼 1–3 个可迁移知识点。不增加评审关卡，不改变五层视觉体系。

默认 Learning；可明确要求 Production（效率优先）或 Deep Learning（深入理论与来源）。参见 [教学协议](references/learning-by-creating.md)。

## 结构

- `SKILL.md`：主入口及完整工作流。
- `references/`：叙事、逐页计划、表达选型、Tufte 风格和 QA 规范。
- `assets/`：可选 HTML/CSS 起始样式（非固定模板）。
- `examples/`：虚构教学案例的六页规划及一张可渲染的示例。
- `scripts/render.py`：使用 Playwright 截取 1080×1440 PNG 并生成联排预览。

## 可选渲染器

安装 Python 依赖与 Chromium：

```sh
pip install -r requirements.txt
python -m playwright install chromium
python scripts/render.py examples/02-architecture.html --out output
```

本地已有 Chromium 时可用 `--chromium /path/to/chromium`。安装适当的中文字体（推荐 Noto Serif/Sans CJK SC），然后检查渲染结果。使用 `--inline` 可将本地 CSS 内联后渲染自包含 HTML/SVG（外部图片需预先嵌入；不支持依赖相对路径的其他资源）。脚本只负责渲染，不会自动完成叙事、选型或事实审核。

验证范围：架构示例使用本地 Chromium 的 `--inline` 模式完成了 PNG 和预览导出；完整文章的自动生成、其他图形工具和默认文件导航模式未做端到端验证。

## 设计来源

- Segel & Heer, [Narrative Visualization: Telling Stories with Data](https://doi.org/10.1109/TVCG.2010.179) (2010)
- Edward Tufte, Visual Explanations, Envisioning Information, The Visual Display of Quantitative Information
- [Tufte CSS](https://github.com/edwardtufte/tufte-css)
- [Tufte Skills](https://github.com/jpoindexter/tufte-skills)
- [Guizang Social Card Skill](https://github.com/op7418/guizang-social-card-skill)（生产流程参考）

这是独立整合的工作流，不是上游项目的官方实现。示例和模板是独立编写，未包含用户私人原稿。暂未指定开源许可证。

## 示例效果

![架构图解教学示例](examples/02-architecture-preview.svg)

虚构教学案例，非实测数据。预览为现有架构示例的独立 SVG 排版版本；[原始 HTML](examples/02-architecture.html) 可使用上述命令渲染。

## 上架简介

[WorkBuddy / skillhub.cn 简洁图文介绍（Markdown）](marketplace/README.md)。
