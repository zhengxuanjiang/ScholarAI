<div align="center">

<img src="https://kyai.cloud/static/img/favicon.svg" width="80" height="80" alt="ScholarAI Logo">

# ScholarAI

**让每一位研究者都拥有顶级 AI 助手**

[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.10+-brightgreen?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Stars](https://img.shields.io/github/stars/your-org/scholar-ai?style=flat-square&color=gold)](https://github.com/your-org/scholar-ai/stargazers)
[![Website](https://img.shields.io/badge/website-kyai.cloud-0ea5e9?style=flat-square)](https://kyai.cloud)

[🚀 立即使用](https://kyai.cloud) ·  [💬 反馈](https://kyai.cloud/feedback) · [⭐ Star 支持我们](#)

---

</div>

## 什么是 ScholarAI？

ScholarAI 是一个面向学术研究者的全能 AI 平台，专为博士生、学者和科研团队设计。

与通用 AI 助手不同，ScholarAI 深度理解学术工作流：从 Introduction 撰写到模拟审稿，从 Rebuttal 回复到科研图表生成，每一个功能都针对真实的学术痛点精心打磨。

```python
# 一行调用，生成完整 Introduction
scholar.generate_intro(
    abstract="We propose a novel transformer architecture...",
    references=24,   # 自动搜索真实文献
    layers=5         # 研究层次自动分析
)
# → 1,847 words · 24 citations · APA formatted
```

---

## ✨ 核心功能

### 📝 Introduction 智能生成
- 输入研究摘要，AI 自动分析研究层次结构
- 对接 **OpenAlex** 真实学术数据库，搜索并引用真实文献
- 支持交互式修改：逐段润色、替换引用、重新生成
- 一键导出 **Word 文档**，含格式化参考文献列表

### 🔬 模拟审稿系统
- 模拟顶会多 Reviewer 并行评审（Area Chair + 3 Reviewers）
- 自动分析论文结构、实验设计、相关工作
- 生成 **Meta-Review** 和量化评分（Soundness / Presentation / Contribution）
- 提前发现潜在问题，大幅提升录用率

### 💬 Rebuttal 助手
- 解析审稿意见，自动识别 Major/Minor 问题
- 为每条意见推荐回复策略（承认 / 反驳 / 实验 / 文献支持）
- 流式 AI 对话，实时讨论最优回复
- 一键生成完整 **Point-by-Point Rebuttal**，支持中英双语 Word 导出

### 📊 科研图表工作室
| 功能 | 说明 |
|------|------|
| AI 对话生成图表 | 描述你想要的图表，AI 直接生成 |
| 多格式导出 | SVG · DOCX · PPTX · LaTeX 三线表 |
| 学术预设模板 | 折线图、柱状图、散点图、混淆矩阵等 |
| 代码输出 | 同步生成 matplotlib / pgfplots 代码 |

### 🖼️ 学术视觉工坊
- AI 生成论文配图、实验流程图、概念示意图
- 支持按套餐分级的云端图片存储（50MB–2GB）
- 自动清理过期图片，节省存储

### 📄 PDF 深度分析
- **VisionPDFExtractorX**：使用多模态视觉模型提取 PDF 全文（含图表、公式）
- 智能问答：针对论文内容的精准 QA
- 支持上传用于 Rebuttal 的审稿意见 PDF

### 🤖 AI 写作助手
- 多模式支持：写作润色 / 英文翻译 / 方法解释 / 实验分析
- 集成三大工具：联网搜索 + 代码解释器 + 网页抓取
- 对话历史持久化，随时恢复上下文



**技术栈：**

| 层级 | 技术 |
|------|------|
| 后端框架 | FastAPI + Uvicorn |
| AI 引擎 | DashScope (通义千问) · 多 Key 轮换池 |
| 学术数据库 | OpenAlex API |
| 数据存储 | SQLite (WAL 模式) · 多库隔离 |
| 认证 | JWT · bcrypt · 失败次数保护 |
| 文档生成 | python-docx · python-pptx |
| 实时通信 | WebSocket |
| 部署 | Docker · Nginx 反向代理 |

---

## 🚀 快速开始

### 环境要求

- Python 3.10+
- DashScope API Key（[申请地址](https://dashscope.aliyuncs.com)）





## 📈 路线图

- [x] Introduction 生成 v2（OpenAlex 真实引用）
- [x] 模拟审稿系统（多 Reviewer + Meta-Review）
- [x] Rebuttal 助手（交互式 + Word 导出）
- [x] 科研图表工作室（SVG/DOCX/PPTX/LaTeX）
- [x] 学术视觉工坊（AI 生图）
- [x] 社交系统（群组 + WebSocket）
- [x] API Key 轮换池 + 告警系统
- [x] DOCX 一键导出（Introduction / 审稿报告 / Rebuttal）
- [ ] 团队协作空间
- [ ] 文献管理器（Zotero 同步）
- [ ] 论文查重预检
- [ ] 移动端 App
- [ ] 私有化部署版本

---

## 🤝 贡献

欢迎 Issue 和 Pull Request！

```bash
# 开发流程
git checkout -b feature/your-feature
# ... 开发 ...
git commit -m "feat: add amazing feature"
git push origin feature/your-feature
# 提交 PR
```

---

## 📄 许可证

[MIT License](LICENSE) · © 2025 ScholarAI

---

<div align="center">

**如果 ScholarAI 对你的科研有帮助，请给我们一个 ⭐**

*让更多研究者发现这个工具*

[🚀 立即使用 ScholarAI](https://kyai.cloud)

</div>
