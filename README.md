<div align="center">

<!-- Logo -->
<img src="https://kyai.cloud/static/img/og-cover.png" alt="ScholarAI" width="720">

<br><br>

# ScholarAI — AI-Powered Academic Research Platform

### 让每一位研究者都拥有 AI 顶级助手

[![Website](https://img.shields.io/badge/🌐_Website-kyai.cloud-0ea5e9?style=for-the-badge)](https://kyai.cloud)
[![Status](https://img.shields.io/badge/Status-Live-22d3ee?style=for-the-badge)]()
[![License](https://img.shields.io/badge/License-Proprietary-334155?style=for-the-badge)]()

**English** | [中文](#中文文档)

</div>

---

## What is ScholarAI?

ScholarAI is an all-in-one AI platform built **specifically for academic researchers**. Unlike generic AI assistants, ScholarAI deeply understands the academic workflow — from writing paper introductions to simulated peer review, from rebuttal response to scientific chart generation. Every feature is crafted to address real pain points in academic research.

**🔗 Try it now: [https://kyai.cloud](https://kyai.cloud)** — Free tier available, no credit card required.

---

## ✨ Core Features

### 📝 Introduction Generator
> Input your abstract → AI searches real literature from OpenAlex → Generates a multi-paragraph Introduction with proper citations

- Searches OpenAlex database for **real, verifiable papers** (with DOI, authors, journal info)
- Supports 3–8 layer hierarchical paragraph generation
- Auto-generates citation list in standard academic format
- Export to **Word (.docx)** with one click

### 🔬 Simulated Peer Review
> Upload your paper PDF → Multiple AI reviewers evaluate in parallel → Get structured feedback before submission

- **3 independent AI reviewers** with different perspectives (methodology, novelty, clarity)
- Generates structured review reports, Meta-Review, and improvement plan
- Scoring system aligned with top venue review standards (NeurIPS, ICLR, ACL format)
- Vision-based PDF extraction — reads figures and tables, not just text

### 💬 Rebuttal Assistant
> Parse reviewer comments → Get point-by-point response strategies → Export formatted rebuttal document

- Auto-parses reviewer comments into structured items
- Suggests response strategies for each point (accept, refute, partially address)
- Integrated literature search for supporting evidence
- Export to **Word (.docx)** with reviewer-friendly formatting (both Chinese & English)

### 📊 Research Chart Studio
> Describe your data → AI generates publication-ready charts → Export to SVG/PPTX/LaTeX

- AI-powered chart generation through natural language conversation
- Supports bar charts, line charts, heatmaps, confusion matrices, and more
- Export formats: **SVG, DOCX, PPTX, LaTeX** — ready for paper submission
- Real-time preview and iterative refinement

### 🎨 Academic Visual Workshop
> Describe your figure → AI generates scientific illustrations → Optimized for academic papers

- AI-generated scientific figures: flowcharts, architecture diagrams, experimental setups
- Multiple AI models: Gemini, GPT-4o, Qwen Image Pro
- Reference image mode: upload a sketch → get a polished academic illustration
- Automatic negative prompt optimization for clean, publication-quality output

### 📄 PDF Deep Analysis
> Upload any paper → AI extracts full text (including figures) → Smart Q&A about the paper

- Vision-model-based extraction reads figures, tables, and equations
- Smart Q&A: ask questions about methodology, results, or specific sections
- Abstract summarization and method reproduction assistance
- Supports papers up to 100 pages

### ✍️ Academic Writing Assistant
> Chat with AI about your research → Get polished academic prose → Multi-tool support

- Deep thinking mode for complex research questions
- Web search integration for up-to-date references
- Code execution for data analysis within conversation
- Context-aware: remembers your paper's context across the conversation

### 👥 Academic Social Hub
> Create research groups → Real-time chat with collaborators → Share AI-generated content

- Group chat with real-time WebSocket messaging
- @AI to get instant answers within group conversations
- Share Introduction, charts, reviews directly to groups
- Friend system, file sharing, reactions, message forwarding

---

## 🚀 Quick Start

1. **Visit** [https://kyai.cloud](https://kyai.cloud) and register (30 seconds)
2. **Choose a mode** from the left sidebar (Introduction, Review, Chart, etc.)
3. **Input your content** — paste abstract, upload PDF, or describe your task
4. **Get results** and export to Word/SVG/PPTX

No installation needed. Works entirely in the browser.

---

## 💰 Pricing

| Plan | Price | Quota (per 4h) | Key Features |
|------|-------|----------------|--------------|
| **Free** | ¥0 | 5 | Introduction, PDF analysis, writing assistant |
| **Basic** | ¥29/mo | 50 | All basic + citation search, Word export |
| **Pro** | ¥39/mo | 100 | Everything + simulated review, rebuttal, visual workshop |
| **Ultimate** | ¥99/mo | 300 | Max priority, 1-on-1 support, custom services |

> 💡 Need more quota? Buy a **¥5 Booster Pack** for 150 credits, valid for 4 hours.

---

## 🛠 Tech Stack

| Component | Technology |
|-----------|-----------|
| Backend | Python, FastAPI, SQLite (WAL mode) |
| AI Models | Qwen3-Max, Qwen-VL-Max, Gemini, GPT-4o |
| Literature | OpenAlex API (250M+ academic works) |
| Frontend | Vanilla JS, Jinja2 Templates |
| Real-time | WebSocket (group chat, notifications) |
| Export | python-docx, python-pptx, SVG, LaTeX |
| Deployment | Nginx (SSL/TLS 1.3), HTTPS |
| Security | JWT (Access + Refresh), bcrypt, rate limiting |

---

## 🔒 Security & Privacy

- All data transmitted over **HTTPS with TLS 1.3**
- Passwords hashed with **bcrypt**
- JWT authentication with **24h access + 7d refresh tokens**
- Your research content is **never used for model training**
- No third-party data sharing
- Rate limiting and brute-force protection

---

## 🙏 Acknowledgments

ScholarAI is built upon and grateful to the following projects and organizations:

| Project / Organization | Contribution |
|----------------------|--------------|
| [OpenAlex](https://openalex.org/) | Open academic metadata (250M+ works) — powering our citation search |
| [DashScope (Alibaba Cloud)](https://dashscope.aliyun.com/) | Qwen series AI models |
| [FastAPI](https://fastapi.tiangolo.com/) | High-performance Python web framework |
| [python-jose](https://github.com/mpdavis/python-jose) | JWT implementation |
| [python-docx](https://python-docx.readthedocs.io/) | Word document generation |
| [python-pptx](https://python-pptx.readthedocs.io/) | PowerPoint generation |
| [PyMuPDF](https://pymupdf.readthedocs.io/) | PDF text and image extraction |
| [KaTeX](https://katex.org/) | Fast LaTeX math rendering |
| [highlight.js](https://highlightjs.org/) | Syntax highlighting |
| [marked.js](https://marked.js.org/) | Markdown parsing |

Special thanks to the global academic research community for feedback and feature suggestions.

---

## 📬 Contact

- **Website**: [https://kyai.cloud](https://kyai.cloud)
- **GitHub**: [github.com/zhengxuanjiang/ScholarAI](https://github.com/zhengxuanjiang/ScholarAI)
- **Email**: support@kyai.cloud

---

<div align="center">

<br>

# 中文文档

</div>

## ScholarAI 是什么？

ScholarAI 是一个**专为学术研究者打造的全能 AI 平台**。与通用 AI 助手不同，ScholarAI 深度理解学术工作流：从 Introduction 撰写到模拟审稿，从 Rebuttal 回复到科研图表生成，每一个功能都针对真实的学术痛点精心打磨。

**🔗 立即体验: [https://kyai.cloud](https://kyai.cloud)** — 免费注册，无需信用卡。

---

## ✨ 核心功能

### 📝 Introduction 智能生成
输入你的论文摘要，AI 自动从 OpenAlex 学术数据库检索真实文献，分层逐段生成带引用的 Introduction，所有引用均可验证（含 DOI、作者、期刊信息）。一键导出 Word 文档。

### 🔬 模拟审稿系统
上传论文 PDF，3 位 AI Reviewer 从不同角度（方法论、创新性、清晰度）并行评审，生成结构化审稿意见、Meta-Review 和改进方案。采用视觉模型提取 PDF 全文（含图表），评分体系对齐 NeurIPS / ICLR / ACL 标准。

### 💬 Rebuttal 助手
自动解析审稿意见为结构化条目，逐条建议回复策略（接受/反驳/部分回应），内置文献搜索支持论证。支持中英文双语导出格式化 Word 文档。

### 📊 科研图表工作室
通过自然语言对话描述数据需求，AI 生成论文级图表（柱状图、折线图、热力图、混淆矩阵等），支持导出 SVG / DOCX / PPTX / LaTeX，无缝嵌入论文。

### 🎨 学术视觉工坊
AI 生成科研配图：流程图、架构图、实验装置图、分子结构等。支持多种 AI 模型（Gemini、GPT-4o、千问图像 Pro），参考图模式可将手绘草图转为专业学术插图。

### 📄 PDF 深度分析
上传任意论文 PDF，视觉模型提取全文（含图表、公式），支持智能问答、摘要提炼、方法复现，最大支持 100 页论文。

### ✍️ 科研写作助手
与 AI 深度对话讨论研究内容，支持深度思考模式、联网搜索、代码执行。上下文感知，记住论文背景，跨轮次协作。

### 👥 学术社交圈
创建研究小组，实时群聊（WebSocket），@AI 在群内即时获取回答，分享 Introduction / 图表 / 审稿报告到群组。好友系统、文件分享、表情回应、消息转发。

---

## 🚀 快速开始

1. 访问 [https://kyai.cloud](https://kyai.cloud)，30 秒注册
2. 在左侧选择功能模式（Introduction / 审稿 / 图表 等）
3. 输入内容 — 粘贴摘要、上传 PDF 或描述需求
4. 获取结果，一键导出 Word / SVG / PPTX

无需安装任何软件，浏览器即可使用。

---

## 💰 套餐定价

| 套餐 | 价格 | 额度 (每4小时) | 核心功能 |
|------|------|---------------|---------|
| **免费版** | ¥0 | 5 | Introduction 生成、PDF 分析、写作助手 |
| **基础版** | ¥29/月 | 50 | 全部基础 + 智能引用、Word 导出 |
| **专业版** | ¥39/月 | 100 | 全部功能 + 模拟审稿、Rebuttal、视觉工坊 |
| **尊享版** | ¥99/月 | 300 | 最高优先级、一对一支持、定制服务 |

> 💡 临时需要额度？购买 **¥5 加油包**，立得 150 额度，4 小时有效。

---

## 🛠 技术栈

| 组件 | 技术 |
|------|------|
| 后端 | Python, FastAPI, SQLite (WAL 模式) |
| AI 模型 | 通义千问3-Max, 千问VL-Max, Gemini, GPT-4o |
| 文献数据 | OpenAlex API (2.5 亿+ 学术成果) |
| 前端 | 原生 JS, Jinja2 模板 |
| 实时通信 | WebSocket (群聊、通知) |
| 文档导出 | python-docx, python-pptx, SVG, LaTeX |
| 部署 | Nginx (SSL/TLS 1.3), HTTPS |
| 安全 | JWT (Access + Refresh Token), bcrypt, 速率限制 |

---

## 🔒 安全与隐私

- 全部数据通过 **HTTPS + TLS 1.3** 加密传输
- 密码使用 **bcrypt** 哈希存储
- JWT 认证：**24 小时 Access Token + 7 天 Refresh Token**
- 你的研究内容**绝不用于模型训练**
- 不与任何第三方分享数据
- 登录失败锁定 + IP 速率限制

---

## 🙏 鸣谢

ScholarAI 的诞生离不开以下项目和组织的支持：

| 项目 / 组织 | 贡献 |
|------------|------|
| [OpenAlex](https://openalex.org/) | 开放学术元数据（2.5 亿+ 学术成果）— 驱动文献引用搜索 |
| [通义大模型 (阿里云)](https://dashscope.aliyun.com/) | 千问系列 AI 模型 |
| [FastAPI](https://fastapi.tiangolo.com/) | 高性能 Python Web 框架 |
| [python-jose](https://github.com/mpdavis/python-jose) | JWT 认证实现 |
| [python-docx](https://python-docx.readthedocs.io/) | Word 文档生成 |
| [python-pptx](https://python-pptx.readthedocs.io/) | PPT 生成 |
| [PyMuPDF](https://pymupdf.readthedocs.io/) | PDF 文本与图片提取 |
| [KaTeX](https://katex.org/) | 数学公式渲染 |
| [highlight.js](https://highlightjs.org/) | 代码语法高亮 |
| [marked.js](https://marked.js.org/) | Markdown 解析 |

特别感谢全球学术研究社区的反馈与功能建议。

---

## 📬 联系我们

- **官网**: [https://kyai.cloud](https://kyai.cloud)
- **GitHub**: [github.com/zhengxuanjiang/ScholarAI](https://github.com/zhengxuanjiang/ScholarAI)
- **邮箱**: support@kyai.cloud

---

<div align="center">

**Made with ♦ for researchers worldwide**

© 2025 ScholarAI

</div>
