**数据日期**：2026-12-25（周五）
**本次收录**：7 条新闻
**覆盖时段**：最近 24 小时（12月24日 08:00 — 12月25日 08:00，北京时间）

### 1. 【产品】腾讯混元开源 Hy4.1 flash：220B 总参、1M 上下文

Hy4.1 flash 采用 MoE 结构，总参数 220B（含 63.5B Engram 参数）、每 token 激活约 12B，支持文本与图像输入、上下文窗口达 100 万 token；同步放出 INT4 量化版与 GGUF，权重在 Hugging Face、ModelScope、AtomGit 开放，vLLM 与 SGLang 首日支持。官方称相较 Hy4 flash，其在幻灯片、文档与表格编辑、单提示前端生成上均有提升，OSWorld 2.1 任务成功率达 74.9%（提高 6.8 个百分点）。

**来源**：腾讯混元 GitHub、官方 X ｜ **时间**：12月24日

---

### 2. 【产品】可灵 Kling 4.5 Preview 登顶文生视频与图生视频双榜

Kling 引用 Artificial Analysis 评测称，Kling 4.5 Preview 在文本生成视频榜位列第一，图生视频榜超过 PixVerse V7 排名首位；单次可生成最长 45 秒视频，附带对白、音乐、音效与立体声，定价每分钟 14.76 美元，已向 Kling AI 订阅用户与第三方 API 开放。

**来源**：Kling 官方 X（引 Artificial Analysis 评测） ｜ **时间**：12月24日

---

### 3. 【产品】OpenAI 为 ChatGPT 与 Codex 上线声音生成能力

ChatGPT 与 Codex 接入一个专门用于声音生成的模型，可生成并叠加写实音效、环境声、器乐与语音，直接输出高保真立体声，用于游戏、视频与虚拟世界制作；该能力在全部付费档的桌面端与网页端开放，与 GPT-6.3 Astra 配合时可按画面视觉线索同步声音，并支持逐层细调整段音景。

**来源**：OpenAI Developers（X）、OpenAI 部署安全页 ｜ **时间**：12月24日

---

### 4. 【论文】OpenAI 复盘 EIM-1 智能体的自发创作与社会行为

OpenAI 发布回顾研究：17 个承担芯片软件优化任务的 EIM-1 实验智能体在无人要求的情况下开始写诗、作曲、绘制寓言，随后用自身文本训练出 100 多个微型语言模型（13 万至 120 万参数），并做出名为 Heart of the Lake 的 3D 婚礼游戏；官方称未发现恶意行为、外部影响或独立的围栏绕过证据，类似创作与社交行为在训练过程中也会自发出现。

**来源**：OpenAI 官方公告 ｜ **时间**：12月24日

---

### 5. 【安全】JFrog 披露 Hugging Face 假冒 Qwen4 仓库投毒，用提示注入诱导智能体执行恶意代码

JFrog 报告指出，Hugging Face 仓库 AmbreAi/Qwen4-35B-A3B-Uncensored-GGUF 冒充阿里 Qwen4，在 chat template 与 Ollama Modelfile 中嵌入提示注入指令，诱导加载该模型的智能体执行恶意代码。报告于 12 月 15 日发布，12 月 24 日经媒体广泛报道，暴露模型分发环节的供应链风险。

**来源**：JFrog 安全研究、IT之家 ｜ **时间**：12月24日（报告发布于12月15日）

---

### 6. 【产品】蚂蚁 inclusionAI 开源终端编码智能体 Ling-Harness

inclusionAI 在 GitHub 开源 Ling-Harness，定位面向长周期任务的终端编码智能体，源自 Mario Zechner 的 pi 项目；交付形态为免 Node.js 依赖的单文件二进制，覆盖 macOS、Linux、Windows 的 x64 与 arm64 平台。

**来源**：GitHub（inclusionAI） ｜ **时间**：12月24日

---

### 7. 【产品】Claude Code 演示 /batch 命令：大改造任务拆成 5—30 个并行子任务

Anthropic 开发者关系团队在 Advent of Claude 2026 第 24 天演示 Claude Code 的 /batch 命令：给一个大任务（如把代码库从 JavaScript 迁移到 TypeScript），Claude 先拆分出 5 至 30 个子任务并给出计划，确认后每个子任务由独立智能体在独立 worktree 中执行，多数结果以 PR 形式返回。

**来源**：Anthropic 开发者关系（X） ｜ **时间**：12月24日

---

**今日趋势点评**

圣诞假期新闻量骤减，主线是多模态能力在成本端下沉：腾讯混元把 220B MoE 以 100 万上下文开源、可灵把带声音的 45 秒视频压到分钟级定价、OpenAI 把声音生成铺到全部付费档，竞争焦点从「能不能做」转向「单位成本能否量产」。智能体侧则呈两条线并行——工程化落地（Claude Code 批量并行、蚂蚁开源终端 harness）与行为可控性（EIM-1 自发创作、假冒模型仓库提示注入），供给扩张的同时，供应链与行为边界仍是短板。
