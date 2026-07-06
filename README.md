<p align="center">
  <img src="assets/images/hero.svg" alt="笔尖灵韵" width="100%" />
</p>

<h1 align="center">笔尖灵韵 — AI 辅助网文写作工作台</h1>

<p align="center">
  <strong>解决卡文、角色写崩、伏笔遗忘——让 AI 成为网文作者的创作伙伴，而非替代者</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Express-4-000000?logo=express" alt="Express" />
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql" alt="MySQL" />
  <img src="https://img.shields.io/badge/DeepSeek-V4-536DFE?logo=openai" alt="DeepSeek" />
  <img src="https://img.shields.io/badge/Tailwind-CSS-06B6D4?logo=tailwindcss" alt="Tailwind" />
  <img src="https://img.shields.io/badge/framer-motion-0055FF?logo=framer" alt="framer-motion" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Pages-25+-blue" alt="Pages" />
  <img src="https://img.shields.io/badge/API_Endpoints-60+-green" alt="APIs" />
  <img src="https://img.shields.io/badge/DB_Tables-10-orange" alt="Tables" />
  <img src="https://img.shields.io/badge/AI_Prompts-16-purple" alt="AI" />
  <img src="https://img.shields.io/badge/Code-~19K_Lines-333" alt="Code Size" />
</p>

---

## 项目概述

「笔尖灵韵」是一款面向网络小说作者的 **AI 辅助写作工具**。核心理念不是"一键生成整本小说"，而是 **AI 辅助作者持续创作**——解决网文连载中最常见的痛点：

- 🧊 **卡文时**：输入一段方向描述，AI 基于全部前文自动生成完整章节
- 🎭 **角色写崩**：人物档案 + 自动变化检测，确保角色言行始终一致
- 🧩 **伏笔遗忘**：自动提取 + 追踪 + 填坑检测，长篇连载不失线
- 📚 **上下文断裂**：五层记忆架构，15000-20000 tokens 精细化上下文管理

> 💡 **快速浏览**：在线查看 [交互式展示页](https://jizhualiuliubei.github.io/-aitxt-showcase/) 含所有截图和功能详解

## 核心功能

### 🤖 AI 章节生成 — 三步入魂

写作从未如此流畅。左侧参考人物档案和伏笔清单，中间顶部输入你的创作方向， 下方 AI 实时流式输出章节内容。

<p align="center">
  <img src="assets/images/write-before.png" alt="写作准备" width="48%" />
  &nbsp;
  <img src="assets/images/write-generated.png" alt="生成结果" width="48%" />
</p>

**写作流程：**

1. **准备素材** — 自动匹配本章涉及的人物，展示未填伏笔供你参考。伏笔可一键插入方向框
2. **AI 生成** — 流式输出实时预览，随时可取消。自动生成网文风格标题 + 规范格式正文
3. **保存处理** — 一键保存，后台自动执行摘要生成、伏笔提取、人物识别等 10 个 AI 任务

<p align="center">
  <img src="assets/images/write-saved.png" alt="保存结果" width="80%" />
</p>

### ✍️ 去AI味引擎 — 写得像真人

双管齐下的去AI味方案：**生成时**系统提示词内置 14 条「真人写手感」规则从源头减少AI味；**保存后**可对任意章节执行去AI味优化，通过 LCS 行级 diff 算法将原文与修改版逐行对比。

<p align="center">
  <img src="assets/images/de-ai-diff.png" alt="去AI味差异对比" width="80%" />
</p>

- 左右双框：原文（黄色标记修改行）vs 去AI版
- 绿色 = 已接受的修改，红色 = 已拒绝的修改
- 逐块独立决定接受或拒绝，也可一键全部接受/拒绝
- 修改结果实时联动，所见即所得

### 👥 人物管理系统 — 角色不再写崩

完整人物档案 + 可视化关系图谱 + AI 自动识别新人物和关系变化。

<p align="center">
  <img src="assets/images/character-cards.png" alt="人物卡片" width="30%" />
  &nbsp;
  <img src="assets/images/character-graph.png" alt="关系图谱" width="30%" />
  &nbsp;
  <img src="assets/images/character-edit.png" alt="人物编辑" width="30%" />
</p>

- **人物卡片**：分页网格布局，彩色头像、角色定位标签、性格预览、完成度指示
- **关系图谱**：framer-motion 力导向布局，可拖拽节点、缩放画布、搜索最短路径
- **AI 优化**：基于角色在故事中的实际表现，AI 自动优化设定，逐字段确认
- **别名识别**：支持 8 种别名标注格式（别名/绰号/又称/外号等），自动去重
- **变化检测**：8 个维度（性格/动机/身份/能力/关系/剧情弧/状态/外貌），保存时自动检测

### 🔮 伏笔追踪系统 — 长篇不失线

自动提取 + 自动填坑检测 + 手动管理，全流程追踪每一条伏笔。

- 每章最多提取 3 条高质量伏笔，自动去重
- AI 自动检测已解决/已推进的伏笔并标记
- 手动标记已填、撤销、删除
- 写作时伏笔列表可搜索翻页，点击插入方向框提醒

### 📊 管理后台 — 数据一目了然

独立的深色主题后台，4 个纯 SVG 交互图表（零外部依赖），全量数据管理。

<p align="center">
  <img src="assets/images/admin-dashboard.png" alt="管理仪表盘" width="48%" />
  &nbsp;
  <img src="assets/images/admin-users.png" alt="用户管理" width="48%" />
</p>

- 环形图/折线图/柱状图，悬停交互，累计/新增切换
- 用户/书籍/章节/人物/伏笔全量管理
- 搜索、排序、筛选、分页、弹窗编辑
- 每日更新统计，进度条展示

### 📚 书籍管理与仪表盘

<p align="center">
  <img src="assets/images/dashboard-top.png" alt="仪表盘上半" width="48%" />
  &nbsp;
  <img src="assets/images/dashboard-bottom.png" alt="仪表盘下半" width="48%" />
</p>

- 39 种网文类型 + 14 种故事基调 + 10 种语言质感自由组合
- 写作仪表盘聚合总纲/人物/章节/伏笔/关键事件
- 章节分页浏览、排序、章号跳转、顺序调整
- 伏笔按状态筛选、搜索、手动标记已填

### 📖 沉浸式阅读体验

<p align="center">
  <img src="assets/images/chapter-read.png" alt="章节阅读" width="60%" />
</p>

- 三种阅读主题（浅色 / 护眼羊皮纸 / 夜间模式）
- 字号 14px-26px 连续调节，偏好自动保存
- 顶部细线进度条 + 上下双导航

### 🌐 阅读广场 & 书架

<p align="center">
  <img src="assets/images/square.png" alt="阅读广场" width="48%" />
  &nbsp;
  <img src="assets/images/user-bookshelf.png" alt="书架" width="48%" />
</p>

- 作品发布到广场，多条件搜索筛选（类型/状态/年份/分类）
- 加入书架收藏，阅读进度自动追踪
- 「继续阅读」直接跳转到上次阅读位置

---

## 项目数据

| 维度 | 数据 |
|------|------|
| 前端页面 | 25+（用户端 17 + 管理后台 8） |
| API 端点 | 60+ |
| 数据库表 | 10 张（InnoDB, utf8mb4, CASCADE FK） |
| AI 提示词函数 | 16 个 |
| 网文类型配置 | 39 种 |
| 故事基调 + 语言质感 | 14 种基调 + 10 种语言质感 |
| 代码量 | ~19,000 行 TypeScript |
| 开发周期 | 8 周（2026-05-09 ~ 2026-06-30） |

---

## 技术架构

| 层级 | 技术栈 |
|------|--------|
| 前端 | React 18 + TypeScript + Vite + Tailwind CSS + framer-motion |
| 后端 | Node.js + Express + TypeScript + Knex.js |
| 数据库 | MySQL 8.0（10 张表） |
| AI 服务 | DeepSeek V4 Flash + MiMo 双提供商热切换 |
| 认证 | JWT（7 天有效期，bcrypt 密码哈希） |
| 部署 | Netlify（前端静态托管）+ ngrok 隧道（后端） |

### 关键架构图

<p align="center">
  <img src="assets/diagrams/architecture.svg" alt="系统架构" width="45%" />
  &nbsp;
  <img src="assets/diagrams/memory-layers.svg" alt="五层记忆" width="45%" />
</p>

<p align="center">
  <img src="assets/diagrams/save-pipeline.svg" alt="保存流水线" width="45%" />
  &nbsp;
  <img src="assets/diagrams/er-diagram.svg" alt="数据库ER图" width="45%" />
</p>

---

## 更多资源

| 资源 | 说明 |
|------|------|
| [交互式展示页](https://jizhualiuliubei.github.io/-aitxt-showcase/) | 🌟 **推荐入口** — 在线浏览，含所有截图和功能详解 |
| [🖥️ 技术演示幻灯片](assets/slides/aitxt-presentation.html) | 🔬 技术深度内容 — 数据库设计、AI 系统、API 体系、架构图（交互式翻页） |
| [PPT 演示](assets/slides/aitxt-presentation.pptx) | 14 页原生可编辑 PowerPoint，适合分享和展示 |

---

## 开源状态

本项目目前为 **个人作品展示**，源码暂不公开。

- 🎯 本仓库用于展示项目成果和个人技术能力
- 💬 欢迎通过 [Issues](../../issues) 交流技术问题
- 📧 如需商业合作或定制开发，请联系作者

## 关于作者

个人全栈项目，8 周独立开发完成。

---

<p align="center">
  <sub>Built with TypeScript · React · Express · MySQL · DeepSeek · ❤️</sub>
</p>