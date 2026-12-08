<a href="https://aitongban.cloud/"><img src="assets/banner.webp" width="100%" alt="朱志勇 · 月明Verse：让 AI 落地，从能用到可控。"></a>

<p align="center">
  <a href="#核心作品"><b>核心作品</b></a> ·
  <a href="#开源沉淀">开源沉淀</a> ·
  <a href="#moonlit-skills">Moonlit Skills</a> ·
  <a href="#技术栈">技术栈</a> ·
  <a href="https://aitongban.cloud/">个人官网</a> ·
  <a href="https://aitongban.cloud/blog">技术文章</a> ·
  <a href="mailto:z17362936917@163.com">邮件</a>
</p>

我是**朱志勇**，网上叫**月明Verse**。AI 全栈与后端工程师（Go / Java / TypeScript / Rust），长期专注 **AI Agent 研发编排、Context / Harness Engineering、MCP / Skill 生态与 Local-First 跨端应用交付**。这里集中记录我的代表作品、开源基础设施与持续的工程实践沉淀。

## 工程沉淀方向

| | 方向 | 实践重点 | 代表作品 / 复盘 |
| :-- | :-- | :-- | :-- |
| 01 | **AI 原生研发与编排** | Context Compilation、多 Agent Git Worktree 并行、真环境端到端验收门禁 | [`product-to-code-orchestrator`](https://github.com/zzyong24/product-to-code-orchestrator) · [长程 AI 研发实践](https://aitongban.cloud/blog/manage-ai-like-new-employee) |
| 02 | **Local-First 全栈与跨端交付** | Tauri 2 (Rust) / Electron 桌面端签名发行、PGlite 本地优先、Swift 原生扩展 | [CreatorOS](https://github.com/zzyong24/Thirdspace-creator) · [媒措 Moving](https://aitongban.cloud/projects/moving) · [禾安成长日记](https://github.com/zzyong24/hean-growth-journal) |
| 03 | **知识系统与 MCP / Skill 生态** | Agent-native 知识库架构、MCP 工具编排、模块化技能生命周期治理 | [ThirdSpace](https://github.com/zzyong24/thirdspace-vault-template) · [用 40 个 MCP 工具搭出知识操作系统](https://aitongban.cloud/blog/tool-dirtywork-ai-intelligent) |
| 04 | **多模态与自动化工作流** | 多平台内容管线、FFmpeg 媒体处理、双路 ASR 与 Skill 化工作流编排 | [Moonlit Skills](#moonlit-skills)（27 个模块化 Skill） |

## 核心作品

### 1. product-to-code-orchestrator · 面向复杂项目的渐进式 AI 研发编排框架

**把产品需求稳定推进为可运行、可验证的代码，解决长程 AI 编程失忆、并行冲突与 Mock 假绿问题。**

- **逐 Task 上下文编译（Context Engineering）**：已在 **15 个实战项目、2,045 个研发任务** 中落地验证；按步骤动态检索最小必要规则并结合 CodeGraph 定位代码符号，将超 200 KB 全量文档编译为中位数约 **7 KB** 的任务级交接包。
- **契约流与真环境门禁（Harness Engineering）**：收敛 `PLAN → CONTRACT → DESIGN → BUILD → SHIP` 五阶段契约流，基于任务 DAG 与 Git Worktree 调度多 Agent 并行，强制真浏览器 + 真数据库端到端验收，框架内置 **355 项自检测试**。

[GitHub 源码](https://github.com/zzyong24/product-to-code-orchestrator) · [交互架构图](https://zzyong24.github.io/product-to-code-orchestrator/) · [实操教程](https://github.com/zzyong24/product-to-code-orchestrator/blob/main/docs/user-guide.zh-CN.md)

### 2. CreatorOS · Local-First AI 内容工作台

**把灵感做成作品，把经验留给下一次创作。** 将账号定位、选题、脚本、多形式创作、发布管理与运营复盘收进同一个本地优先桌面端。

<a href="https://creatoros.aitongban.cloud/#demo"><img src="assets/creatoros.webp" width="100%" alt="CreatorOS 多平台创作者总览真实界面：账号管理、已采集作品与运营数据；点击观看产品演示"></a>

- **跨端架构**：基于 **Tauri 2 (Rust) + Next.js 16 + PGlite / PostgreSQL** 构建，交付经 Apple Developer ID 签名公证的 macOS 客户端与 Windows 安装包。
- **Durable Agent 运行时**：独立 Worker 接入 Pi SDK 与 Codex (ACP) 双引擎，结合 Rust 沙箱、执行租约、持久化检查点与游标式 SSE，实现长耗时多轮工具调用随时暂停、断线补读与崩溃续跑，多账号隔离贯通 36 张核心表。

[观看 87 秒产品演示](https://creatoros.aitongban.cloud/#demo) · [产品介绍](https://creatoros.aitongban.cloud/) · [GitHub 仓库](https://github.com/zzyong24/Thirdspace-creator)

### 3. 媒措 Moving · AI 视频桌面创意中心

<a href="https://aitongban.cloud/projects/moving"><img src="assets/moving.webp" width="100%" alt="媒措 Moving 客户端真实界面"></a>

面向短视频与多模态创作的一站式 **Electron 桌面端（macOS / Windows）**，贯通想法、剧本、口播稿、源视频与图片素材全流程；内置异步视频任务续取与 `ffprobe` 校验、FFmpeg 切点自适应抽帧与零转码直拼、`safeStorage` 凭据隔离及云端 / 本地 `faster-whisper` 双路 ASR。

[项目介绍](https://aitongban.cloud/projects/moving) · [GitHub 仓库](https://github.com/zzyong24/Thirdspace-moving)

### 更多独立产品与客户端实践

| 项目 | 形态 / 技术栈 | 简介 |
| :-- | :-- | :-- |
| [禾安成长日记](https://github.com/zzyong24/hean-growth-journal) | 开源 · Expo RN / Swift / Lua | iOS 多模态育儿记录应用，原生集成 Siri App Intents、Live Photo、WidgetKit 与智能硬件语音 MCP。 |
| [AITerm](https://github.com/zzyong24/AITerm) | 开源 · Electron / Vue | 多终端管理器，将终端、编辑器与 Git 整合进统一窗口的多项目 AI 开发工作区。 |
| [ThirdSpace](https://github.com/zzyong24/thirdspace-vault-template) | 开源模板 · Agent-native | 零配置知识库操作系统模板：资料按规则自动归位，任意 AI Agent 均可直接接手整理。 |
| [Msg-collect](https://msgcollect.aitongban.cloud) | 本地部署 · Web | 视频、网页、PDF 转写与信息提取，接入自有模型总结，数据留在本地。 |
| [AI 童伴](https://companion.aitongban.cloud) | Web 应用 | 面向亲子场景的 AI 对话质量分析工具，快速评估对话引导效果。 |

## 开源沉淀

| 项目 | 说明 | |
| :-- | :-- | :-- |
| [thirdspace-vault-template](https://github.com/zzyong24/thirdspace-vault-template) | 知识库操作系统模板，Agent-native、零配置，任意 AI Agent 均可驱动 | <img src="https://img.shields.io/github/stars/zzyong24/thirdspace-vault-template?style=flat-square&label=%E2%98%85&labelColor=10233a&color=9b4f2c" alt="Star"> |
| [hermes-openclaw-book](https://github.com/zzyong24/hermes-openclaw-book) | AI 智能体架构实战手册：Hermes + OpenClaw 双框架深度对比与选型指南 | <img src="https://img.shields.io/github/stars/zzyong24/hermes-openclaw-book?style=flat-square&label=%E2%98%85&labelColor=10233a&color=9b4f2c" alt="Star"> |
| [thirdspace-dashboard](https://github.com/zzyong24/thirdspace-dashboard) | ThirdSpace 的 Obsidian 可视化控制台插件（TypeScript） | <img src="https://img.shields.io/github/stars/zzyong24/thirdspace-dashboard?style=flat-square&label=%E2%98%85&labelColor=10233a&color=9b4f2c" alt="Star"> |
| [AITerm](https://github.com/zzyong24/AITerm) | 多终端管理器，基于 Electron + Vue 的 AI 开发工作区 | <img src="https://img.shields.io/github/stars/zzyong24/AITerm?style=flat-square&label=%E2%98%85&labelColor=10233a&color=9b4f2c" alt="Star"> |
| [skills-judgment](https://github.com/zzyong24/skills-judgment) | Skill 生命周期治理框架，让技能库随真实使用自然演进 | <img src="https://img.shields.io/github/stars/zzyong24/skills-judgment?style=flat-square&label=%E2%98%85&labelColor=10233a&color=9b4f2c" alt="Star"> |
| [thirdspace-pub](https://github.com/zzyong24/thirdspace-pub) | 基于 MCP 协议的个人知识管理系统 | <img src="https://img.shields.io/github/stars/zzyong24/thirdspace-pub?style=flat-square&label=%E2%98%85&labelColor=10233a&color=9b4f2c" alt="Star"> |
| [douyin-im-grabber](https://github.com/zzyong24/douyin-im-grabber) | 抖音群聊全量导出为 JSON / Markdown，同时提供 Hermes Skill 封装 | <img src="https://img.shields.io/github/stars/zzyong24/douyin-im-grabber?style=flat-square&label=%E2%98%85&labelColor=10233a&color=9b4f2c" alt="Star"> |
| [obsidian-lingxi](https://github.com/zzyong24/obsidian-lingxi) | 灵犀 · Skill 驱动的 Obsidian AI 对话插件 | <img src="https://img.shields.io/github/stars/zzyong24/obsidian-lingxi?style=flat-square&label=%E2%98%85&labelColor=10233a&color=9b4f2c" alt="Star"> |
| [product-to-code-orchestrator](https://github.com/zzyong24/product-to-code-orchestrator) | 渐进式 AI 编程编排脚手架：Context 编译、契约流与真环境验收门禁 | <img src="https://img.shields.io/github/stars/zzyong24/product-to-code-orchestrator?style=flat-square&label=%E2%98%85&labelColor=10233a&color=9b4f2c" alt="Star"> |

<details>
<summary><b>更多工具与工程实验</b></summary>

| 项目 | 说明 |
| :-- | :-- |
| [video_cut](https://github.com/zzyong24/video_cut) | 口播视频自动剪辑：本地 Whisper 转录 + AI 口误识别 + 网页审核 |
| [thirdspace-aigc-workbench](https://github.com/zzyong24/thirdspace-aigc-workbench) | AI 视频制作工作台：剧本、三视图、分镜提示词、审片与制作队列 |
| [director-seedance-prompt](https://github.com/zzyong24/director-seedance-prompt) | 导演级电影语言提示词系统，适配 Seedance |
| [grokbot-team-kit](https://github.com/zzyong24/grokbot-team-kit) | 1 总管 + 多专员的 Bot 协作团队框架：岗位卡、审批规则与工具 |
| [moonos](https://github.com/zzyong24/moonos) | AI 资产主权控制面：可迁移、可治理的记忆、提示词与工作流 |
| [Know-share](https://github.com/zzyong24/Know-share) | 个人 Agent 的知识模块交换与撮合平台 |
| [mkd2pic](https://github.com/zzyong24/mkd2pic) | Markdown 一键转图片工具 |

</details>

## Moonlit Skills

将高频研发与内容工作流拆解为可独立安装、可组合复用的 Skill，每个 Skill 独立维护。**[从内容引擎开始 →](https://github.com/zzyong24/moonlit-content-engine)**

| 环节 | Skill |
| :-- | :-- |
| 选题与研究 | [选题雷达](https://github.com/zzyong24/moonlit-topic-radar) · [选题引擎](https://github.com/zzyong24/moonlit-topic-engine) · [对标研究](https://github.com/zzyong24/moonlit-benchmark-research) · [抖音数据萃取](https://github.com/zzyong24/moonlit-douyin-extractor) · [抖音转写](https://github.com/zzyong24/moonlit-douyin-transcribe) · [抖音主播批量转写](https://github.com/zzyong24/moonlit-douyin-anchor-transcribe) |
| 内容与写作 | [内容引擎](https://github.com/zzyong24/moonlit-content-engine) · [商业内容写作](https://github.com/zzyong24/moonlit-business-copywriter) · [去 AI 味](https://github.com/zzyong24/moonlit-de-ai-perception) · [口述成纲](https://github.com/zzyong24/moonlit-oral-to-outline) · [公众号写作](https://github.com/zzyong24/moonlit-wechat-article) · [朋友圈文案](https://github.com/zzyong24/moonlit-wechat-moments) · [X 短帖](https://github.com/zzyong24/moonlit-x-short) · [小红书图文](https://github.com/zzyong24/moonlit-xiaohongshu) |
| 视觉与视频 | [宇航员线稿](https://github.com/zzyong24/moonlit-astronaut-illustration) · [材料信息图](https://github.com/zzyong24/moonlit-material-illustration) · [解说画布](https://github.com/zzyong24/moonlit-explainer-canvas) · [视频脚本](https://github.com/zzyong24/moonlit-video-script) · [HTML 信息视频](https://github.com/zzyong24/moonlit-html-video) · [真人出镜视频](https://github.com/zzyong24/moonlit-talking-head-video) · [数字人视频](https://github.com/zzyong24/moonlit-avatar-video) · [视频封面](https://github.com/zzyong24/moonlit-video-cover) |
| 发布与分发 | [社交图文发布](https://github.com/zzyong24/moonlit-social-publisher) · [四平台视频发布](https://github.com/zzyong24/moonlit-video-publisher) · [公众号排版](https://github.com/zzyong24/moonlit-wechat-publisher) · [抖音封面批量更新](https://github.com/zzyong24/moonlit-douyin-cover-updater) |
| 沉淀方法 | [Skill 设计师](https://github.com/zzyong24/moonlit-skill-creator) |

## 技术栈

- **后端与数据**：`Go (Gin / tRPC)` · `Java (Spring Boot / Cloud)` · `Python (FastAPI)` · `MySQL / PostgreSQL / PGlite` · `Redis` · `Kafka` · `StarRocks`
- **全栈与跨端**：`TypeScript` · `React / Next.js` · `Vue` · `Tauri 2 (Rust)` · `Electron` · `React Native (Expo) / Swift` · `Lua`
- **AI 与工程体系**：`Agent Runtime (Pi SDK / Codex ACP)` · `MCP / Skill` · `Context & Harness Engineering` · `Evals` · `FFmpeg` · `Ed25519`

## 找到我

[官网](https://aitongban.cloud/) · [文章](https://aitongban.cloud/blog) · [抖音](https://www.douyin.com/user/MS4wLjABAAAAZ0Bu__OWbtZcIeDYZ9kLtt8mOGJ7nW9m0w19oj8w4uI) · [B 站](https://space.bilibili.com/431834368) · [小红书](https://www.xiaohongshu.com/user/profile/5fc519460000000001003129) · [X](https://x.com/zhu1894341) · [邮件](mailto:z17362936917@163.com)

<p align="center"><sub>让 AI 落地，从能用到可控。 · 朱志勇 · 月明Verse</sub></p>
