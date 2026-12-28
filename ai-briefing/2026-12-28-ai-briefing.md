# 每日 AI 新闻简报【Trae】

**数据日期**：2026-12-28（周一）
**本次收录**：5 条新闻
**覆盖时段**：最近 24 小时（12-27 08:00 — 12-28 08:00，北京时间）

### 1. 【论文】OpenAI 宣称证明强 BSD 猜想：8 篇手稿 2478 页，主要陈述经 Lean 校验

继 6 天前给出 BSD 猜想弱形式（秩部分）证明后，OpenAI 于当地时间 12 月 25 日更新官方 math 仓库，宣称对任意数域上的阿贝尔簇证明了 L 函数在 1 处的首项系数恰为 BSD 公式预测值、消失阶等于 Mordell–Weil 秩，并附 Tate–Shafarevich 群有限性等配套论文与 Lean 形式化文件；8 篇预印本合计 2478 页，均未经同行评审，Brockman 于 12-27 转发，数学界对多篇「AI 证明」共用张量欧氏几何框架、以及 Lean 是否被绕过提出质询（MIT、滑铁卢大学独立复核暂未发现 Lean 漏洞）。

**来源**：OpenAI 官方 math 仓库（github.com/openai/math）｜ Greg Brockman X ｜ IT之家、CASRAI
**时间**：2026-12-27

---

### 2. 【安全】DeepMind 为 Gemini 上线密码分析专项防护，并收紧禁用政策

Google DeepMind 发布博客称，已在最新 Gemini 模型（Carbon、Neon）上线密码分析专用防护，阻止模型破解广泛使用的密码方案、削弱密码学困难假设或缩小影响密码学的复杂度类差距，并将更新生成式 AI 禁用政策，明确禁止用其模型降低通用密码学安全性；官方称此举回应 12-02 NSA、CISA 与 ONCD 关于加速迁移后量子加密的公告，对防御性安全、教学与数学证明辅助影响有限，但双用途请求可能出现少量误拒。

**来源**：Google DeepMind 官方博客
**时间**：2026-12-27

---

### 3. 【产品】Perplexity 编程 harness 上线 9 天破 2 万亿 tokens，单日新增 1 万亿

Perplexity CEO Aravind Srinivas 披露，其多模型、多智能体编程 harness 在 Mac、Windows 客户端与 CLI 上线 9 天累计处理超过 2 万亿 tokens，其中最近 1 万亿在单日内产生，并称用量仍在加速；该 harness 允许在一条会话中切换前沿闭源模型与开源权重模型，并可让多个模型交叉检查 diff 后再提交 PR。

**来源**：Aravind Srinivas X ｜ Perplexity 官方工程方案页
**时间**：2026-12-27

---

### 4. 【产品】Google AI Studio 将支持第三方编码智能体免费直部署

Google AI Studio 负责人 Logan Kilpatrick 透露，开发者将可直接用外部编码智能体（Antigravity、OpenAI Codex、Claude Code、Open Code）把应用部署到 AI Studio，目前处于早期访问测试，正式上线后完全免费，等于把「模型调用—编码代理—托管发布」链路向第三方 CLI 开放。

**来源**：Logan Kilpatrick（Google AI Studio 负责人）X
**时间**：2026-12-27

---

### 5. 【产品】Cohere 把 Transcribe 2.0 生态扩至近 40 家伙伴，并开放 Axolotl 自定义微调

Cohere 宣布其开源语音转写模型 Transcribe 2.0 的接入平台从首批 20 家扩至近 40 家，同时支持开发者用 Axolotl 在自有声学与对话数据上做自定义微调；模型继续以 Apache 2.0 权重与托管服务双轨供给，覆盖 14 种语言并带词级时间戳。

**来源**：Cohere 官方 X ｜ Cohere 文档更新日志
**时间**：2026-12-27

---

**今日趋势点评**

当日主线是「AI 参与数学证明后的验证压力」：OpenAI 在弱形式之后 6 天再宣称攻克强 BSD，把争议从模型能力转到 Lean 形式化是否可信、人类同行评审如何跟上。安全侧则出现护栏前移到能力边界的新样本——DeepMind 主动限制 Gemini 的密码分析能力并同步修订禁用政策，与监管机构的后量子迁移节奏对齐。资本与标准侧仍处年末静默期，24 小时内无可多源验证的新融资、并购或标准文件，产品侧的主线是互操作：第三方编码代理直部署、多模型会话编排都在把「入口」从单一厂商转向开发者工作流。
