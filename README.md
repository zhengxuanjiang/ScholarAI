<div align="center">

<img src="https://kyai.cloud/static/img/favicon.svg" width="80" height="80" alt="ScholarAI Logo">

# ScholarAI

**让每一位研究者都拥有顶级 AI 助手**

[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.10+-brightgreen?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Stars](https://img.shields.io/github/stars/your-org/scholar-ai?style=flat-square&color=gold)](https://github.com/your-org/scholar-ai/stargazers)
[![Website](https://img.shields.io/badge/website-kyai.cloud-0ea5e9?style=flat-square)](https://kyai.cloud)

[🚀 立即使用](https://kyai.cloud) · [📖 文档](https://kyai.cloud/docs) · [💬 反馈](https://kyai.cloud/feedback) · [⭐ Star 支持我们](#)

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
- 输入研究摘要，AI 自动分析研究层次结构（背景 → 相关工作 → 挑战 → 方法 → 贡献）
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

---

## 🏗️ 技术架构

```
scholar-ai/
├── backend/
│   ├── app.py               # FastAPI 主入口
│   ├── api_keys.py          # API Key 轮换池（多 Key 故障转移）
│   ├── alerts.py            # 系统告警中心（邮件通知管理员）
│   ├── db.py                # SQLite WAL 模式统一接口
│   ├── export_docx.py       # DOCX 导出工具
│   ├── auth/                # JWT 认证 + 登录失败保护
│   ├── intro/               # Introduction 生成（OpenAlex + DashScope）
│   ├── review/              # 模拟审稿系统
│   ├── rebuttal/            # Rebuttal 助手
│   ├── chart_studio/        # 科研图表（SVG/DOCX/PPTX/LaTeX）
│   ├── visual_studio/       # 学术视觉工坊
│   ├── social/              # 社交系统（WebSocket 实时消息）
│   ├── quota_api/           # 配额管理（4小时周期 + 加油包）
│   └── health.py            # 健康检查 + 告警触发
└── frontend/
    ├── templates/           # Jinja2 HTML 模板
    └── static/              # CSS / JS / 图片资源
```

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

### 安装

```bash
# 克隆仓库
git clone https://github.com/your-org/scholar-ai.git
cd scholar-ai

# 安装依赖
pip install -r requirements.txt

# 配置环境变量
cp .env.example .env
# 编辑 .env，填入你的 API Key
```

### 配置 `.env`

```env
# 支持多个 Key，自动故障转移
DASHSCOPE_API_KEY=sk-key1,sk-key2,sk-key3

# 用 openssl rand -hex 32 生成
SECRET_KEY=your_super_secret_key

# 生产环境填写你的域名
CORS_ORIGINS=https://your-domain.com

# SMTP 邮件配置（用于验证码和告警通知）
SMTP_EMAIL=your@email.com
SMTP_PASSWORD=your_smtp_password

# 超级管理员账号（逗号分隔）
ADMIN_USERS=admin
```

### 启动

```bash
# 开发模式
python run.py --reload

# 生产模式
python run.py --host 0.0.0.0 --port 8000
```

访问 `http://localhost:8000` 即可使用。首次启动自动创建默认管理员账号 `admin / admin123`（**请立即修改密码**）。

### Docker 部署

```bash
docker build -t scholar-ai .
docker run -d -p 8000:8000 --env-file .env scholar-ai
```

---

## 💰 商业化设计

ScholarAI 内置完整的 SaaS 商业化基础设施：

| 功能 | 说明 |
|------|------|
| 四档套餐 | 免费 / 基础(¥29) / 专业(¥39) / 尊享(¥99) |
| 配额系统 | 4小时重置周期 + 加油包 + 奖励额度 |
| 订单管理 | 创建订单 → 用户支付 → 管理员审核 → 自动开通 |
| 邀请系统 | 邀请码 + 双向奖励 |
| 积分体系 | 签到 / 邀请 / 积分兑换额度 |
| 站内信 | 管理员消息 / 广播 / 优惠券推送 |
| 管理后台 | 用户管理 / 数据仪表盘 / 健康监控 |

---

## 🔒 安全特性

- **JWT 认证**：30天 Token，支持刷新
- **登录保护**：同 IP 连续失败 5 次锁定 15 分钟
- **速率限制**：登录 10次/分钟，注册 5次/分钟
- **CORS 配置**：精确白名单，禁止通配符
- **API Key 池**：多 Key 轮换，单 Key 欠费自动切换
- **告警系统**：数据库故障/磁盘不足/API Key 全失效时邮件通知管理员
- **SQLite WAL**：写操作不阻塞读，启动时自动清理过期文件

---

## 📊 系统监控

```bash
# 公开健康检查（适合 UptimeRobot / 宝塔监控）
GET /health
→ {"status": "ok", "timestamp": "2025-03-15T10:00:00", "version": "6.0.0"}

# 详细检查（管理员）
GET /api/health
→ 数据库延迟 · 磁盘使用率 · API Key 状态 · 最近1小时调用量

# 主动检查并触发告警（管理员）
GET /api/health/check
→ 检测到问题时自动发送邮件给所有管理员
```

---

## 🔧 管理工具

```bash
# 命令行管理工具
python manage.py add-admin zxj          # 设置管理员
python manage.py remove-admin username  # 取消管理员
python manage.py list-admins            # 查看管理员列表
python manage.py set-password admin     # 重置密码（交互式）
python manage.py list-users --plan pro  # 列出专业版用户
python manage.py gen-secret             # 生成随机 SECRET_KEY
python manage.py check-config           # 检查配置完整性
```

---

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
