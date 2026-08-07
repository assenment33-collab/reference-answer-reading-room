# 参考答案阅览室 Skill

> 适用于 [WorkBuddy](https://www.codebuddy.cn/docs/workbuddy/Overview) 的深度阅读策展技能包 —— 模拟「参考答案阅览室」社区的内容形态与审美风格，提供反碎片化阅读服务。

## 简介

本 Skill 以「参考答案阅览室」为范式，帮助你在 WorkBuddy 中完成深度内容的策展与导读。它覆盖每日深度长文、专题策展、参考周刊/月刊、前路人、经典书单与文章精读，并遵循三条筛选标准：

- **有益的，而非吸睛的**：18 个人生课题，有意识地设计工作和生活
- **一手的，而非转述的**：来自顶级实践者的一手内容，引用原文、原话、原问题
- **经典的，而非流行的**：经典内容更具备穿越周期的能力

## 八大能力模块

| 模块 | 覆盖内容 |
|------|----------|
| 📖 每日深度长文 | 信息食谱式长文推荐：标题、作者、核心论点、关键摘录、阅读理由 |
| 📂 领域专题策展 | 商业、科技、产品、人文、思维、效率等领域的专题清单 |
| 📰 参考周刊 | 每周一期泛读周刊，关注商业/科技/产品/人文/思维/效率 |
| 🗓️ 参考月刊 | 每月一期主题月刊，建立对世界更系统的认知 |
| 🧭 前路人 | 介绍顶级实践者，提炼身份标签、核心观点与思考问题 |
| 📚 参考书 | 基于“经典、穿越周期”原则推荐书单与阅读时机 |
| 📅 每日日历 | 生成日期、名言、出处、宜/忌、历史上的今天 |
| ✍️ 文章精读 | 摘要、结构划分、重点高亮、概念解释、延伸问题 |

## 安装方式

### 方式一：直接安装

将本仓库克隆到 WorkBuddy 的 skills 目录：

```bash
# 用户级（所有项目可用）
git clone https://github.com/assenment33-collab/reference-answer-reading-room.git ~/.workbuddy/skills/reference-answer-reading-room

# 或项目级（仅当前项目可用）
git clone https://github.com/assenment33-collab/reference-answer-reading-room.git .workbuddy/skills/reference-answer-reading-room
```

### 方式二：下载 zip 包

下载仓库中的 `reference-answer-reading-room.zip`，解压到 skills 目录即可。

## 使用方法

安装后在 WorkBuddy 对话中直接触发，例如：

- “帮我做一份关于产品思维的专题”
- “今天的信息食谱推荐一篇”
- “介绍一下纳瓦尔这位前路人”
- “推荐几本穿越周期的好书”
- “帮我精读这篇文章”

Skill 会自动激活，按对应模块生成克制、系统、反碎片化的内容。

## 技能结构

```
reference-answer-reading-room/
├── SKILL.md                              # 技能主文件（触发条件、能力边界、输出规范）
├── references/
│   └── curation_framework.md             # 详细策展框架与八模块输出模板
├── reference-answer-reading-room.zip     # 打包文件（可直接分发）
├── index.html                            # GitHub Pages 展示页
├── prompt.md                             # 可直接复制使用的提示词
└── README.md
```

## 约束与边界

- 不连接「参考答案阅览室」真实付费数据库，基于其公开形态与审美风格提供服务
- 不编造来源；不确定内容标「待验证」，无法获取标「暂缺」
- 提供阅读建议与知识结构，不替代用户自己的判断

## License

MIT
