# 01MVP Skills Handbook

我从 2025 年初开始系统整理 Agent Skill 的使用方法和最佳实践，持续迭代到现在。市面上讲 Skill 的资料不少，但大多是"什么是 Skill"的概念介绍，或者某个 Skill 的单独教程——很少有人把**从入门到自己写 Skill 的完整路径**讲清楚，而且持续更新。

这本手册就是我做的这件事。

**如果你已经在用 Codex、Claude Code、Cursor、Trae、WorkBuddy 这类工具，但还没系统了解过 Skill，那这本手册值得花半小时翻一遍。**

![](preview.jpeg)

## 这本手册有什么

| 章节 | 内容 |
|------|------|
| [快速入门](https://01mvp.com/docs/skills/quickstart) | 5 分钟搞懂 Skill 是什么、怎么装、怎么用。不需要写代码。 |
| [发现 Skill](https://01mvp.com/docs/skills/discovery) | skills.sh、Skillhub、官方商店——去哪找好用的 Skill |
| [Skill 拆解](https://01mvp.com/docs/skills/anatomy) | SKILL.md 的每个字段、scripts/references/assets 目录怎么用，写了一个完整示例 |
| [Top 50 精选](https://01mvp.com/docs/skills/skills-top50) | 按场景分类的前 50 个实用 Skill，附安装命令，复制就能用 |
| [开发者推荐](https://01mvp.com/docs/skills/developer) | 代码质量、UI 设计、调试、Git 工作流——开发者的日常 Skill 组合 |
| [内容创作者推荐](https://01mvp.com/docs/skills/content-creator) | 写作、润色、排版、多平台分发 |
| [产品经理推荐](https://01mvp.com/docs/skills/product-manager) | PRD、需求分析、竞品调研、原型设计 |
| [创建 Skill](https://01mvp.com/docs/skills/advanced) | 把你重复做了 3 次以上的流程，固化成自己的 Skill |
| [Skill 的局限](https://01mvp.com/docs/skills/skill-pitfalls) | 装太多反而更差，以及其他常见坑 |
| [FAQ](https://01mvp.com/docs/skills/faq) | Skill vs MCP vs Rules vs Sub-agents 的区别，以及其他常见问题 |
| [npx skills CLI](https://01mvp.com/docs/skills/npx-skills-cli) | 命令行管理 Skill 的标准方式 |
| [Skills with MCP](https://01mvp.com/docs/skills/skills-with-mcp) | Skill 和 MCP 怎么配合使用 |

## 博主 Skill 系列

手册里有一个「博主 Skill 系列」专题，拆解知名创作者开源的 Skill 合集，看别人怎么写 Skill 是最快的学习方式：

| 博主 | 风格 | 擅长领域 |
|------|------|----------|
| [宝玉](https://01mvp.com/docs/skills/series/baoyu-skills) | 公众号写作和 PPT 制作 | 内容创作 |
| [Matt Pocock](https://01mvp.com/docs/skills/series/mattpocock-skills) | TypeScript 教学风格，严谨 | 调试、TDD、架构 |
| [Khazix](https://01mvp.com/docs/skills/series/khazix-skills) | 写作和内容 | 写作工作流 |
| [归藏](https://01mvp.com/docs/skills/series/guizang-skills) | 设计和视觉 | PPT、YouTube 分析 |
| [花叔](https://01mvp.com/docs/skills/series/huashu-skills) | 前端和交互 | 原型、动画、HTML 设计 |
| [MakerJackie](https://01mvp.com/docs/skills/series/makerjackie-skills) | 实战型，偏工程和内容创作 | 部署、内容分发、设计系统 |

## 推荐阅读方式

- **第 1 周**：看 [快速入门](https://01mvp.com/docs/skills/quickstart)，装 1-2 个 Skill，在真实任务里试试。
- **第 2 周**：按你的身份选推荐（[开发者](https://01mvp.com/docs/skills/developer) / [内容创作者](https://01mvp.com/docs/skills/content-creator) / [产品经理](https://01mvp.com/docs/skills/product-manager)），组合 5-10 个常用的。
- **第 3 周**：看 [创建 Skill](https://01mvp.com/docs/skills/advanced)，把你自己的工作流程写成 Skill。

## 为什么要做这个

Skill 是一个开放标准，Claude Code、Cursor、Windsurf、Trae、CodeBuddy、Codex CLI、Goose 都支持。装一个 Skill，换工具也能接着用。

但问题是——大多数人知道 Skill 的存在，不知道怎么选、怎么用、怎么写。市面上要么是官方文档（偏技术细节），要么是某个博主的单篇教程（偏个人经验）。缺的是一个**从零到能自己写 Skill 的完整手册**，而且要随着生态发展持续更新。

我写的这本就是这个定位。不是 awesome list，不是官方文档翻译，是实战中总结出来的、面向普通用户的使用手册。

---

**开始阅读 → [01mvp.com/docs/skills](https://01mvp.com/docs/skills)**
