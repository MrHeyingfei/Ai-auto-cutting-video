# NS AI Animata - 小说转影视 AI 创作工具

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![React](https://img.shields.io/badge/React-19.2.3-blue.svg)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8.2-blue.svg)
![Vite](https://img.shields.io/badge/Vite-6.2.0-purple.svg)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.1.18-cyan.svg)
![HeroUI](https://img.shields.io/badge/HeroUI-2.8.7-green.svg)

## 项目简介

**NS AI Animata** 是一款 AI 驱动的小说转影视全流程创作工具，采用 Local-First 架构，所有数据存储在本地，无需后端服务器即可运行。面向影视创作爱好者，从小说文本到影视作品一站式生成，支持 8 种预设美术风格、多 AI 提供商集成、完整的分镜-关键帧-视频生成工作流。

- 🏠 **完全本地运行** - 无需后端服务器，数据存储在本地文件系统
- 🎭 **智能剧本解析** - AI 自动提取角色、场景、分镜，支持进度追踪
- 🎨 **多风格角色设计** - 8 种预设风格，支持角色一致性控制
- 🎬 **关键帧工作流** - 分镜自动拆分为关键帧，支持参考图生图
- 🎵 **音频管理系统** - 对话/音效/音乐分类管理
- 📊 **剧本深度分析** - 故事结构、情感弧线、视觉风格自动识别
- 🤖 **多 AI 提供商** - 支持火山引擎、Vidu、ModelScope，可自定义模型
- ⚡ **高效任务队列** - 并发控制、失败重试、实时状态监控

## 核心功能模块

### 1. 剧本管理
- 支持 TXT / DOCX 格式导入
- 基于 LLM 的五阶段智能解析（元数据 → 角色 → 场景 → 物品 → 分镜）
- 实时进度追踪，支持后台运行
- 质量评估报告生成
- 创作意图配置（短剧/电影/纪录片风格选择）

### 2. 剧本深度分析
- **故事结构分析** - 三幕式/英雄之旅自动识别
- **情感弧线可视化** - 情绪节点和强度曲线
- **视觉风格识别** - 美术指导、色调、光影风格自动提取
- **时代背景分析** - 年代、地理、季节一致性校验

### 3. 角色设计
- 8 种预设风格（电影质感、高清实拍、暗黑哥特、赛博朋克、日漫风格、新海诚风、游戏原画）
- 批量生成多张方案
- 参考图系统，保持角色一致性
- 三视图支持（正面/侧面/背面/四分之三）

### 4. 场景构建
- 支持 9 种构图比例（1:1 / 16:9 / 9:16 / 4:3 / 3:4 / 3:2 / 2:3 / 21:9 / 9:21）
- 多视角支持（全景/广角/细节/鸟瞰）
- 批量生成多个场景变体

### 5. 分镜管理
- 分镜列表按场景分组展示，支持拖拽排序
- LLM 自动将分镜拆分为多个关键帧
- 自动关联角色和场景资产作为参考图
- 文生图和参考图生图两种模式
- 一键将分镜转换为视频片段

### 6. 视频生成
- 图生视频（Image-to-Video）支持首帧和首尾帧控制
- 文生视频（Text-to-Video）
- 运镜参数调节（推拉摇移）
- 集成 Vidu 和火山引擎视频模型

### 7. 音频管理
- 音频库分类管理（对话/音效/音乐）
- 搜索和预览功能
- 批量音频生成

### 8. 时间线编辑器
- 多轨道时间轴（视频/音频/字幕）
- 片段拖拽排序
- 转场效果配置
- 音量淡入淡出控制

### 9. 模型配置
- 多 AI 提供商支持（火山引擎、Vidu、ModelScope）
- 自定义添加任意模型 ID
- 高级参数配置（Temperature、Max Tokens）
- 模型分组展示（视频/图像/文本/音频）
- 健康检查和智能路由

## 技术架构

### 核心技术栈

| 类别 | 技术 |
|------|------|
| 框架 | React 19 + TypeScript 5.8 |
| 构建 | Vite 6 |
| 样式 | Tailwind CSS 4 + HeroUI 2 |
| 动画 | Framer Motion 12 |
| 图标 | Lucide React |
| 文档解析 | mammoth (Word) |
| 路由 | React Router 7 |
| 验证 | Zod 3 |
| 测试 | Vitest + Testing Library |

### 本地架构

```
浏览器 (Chrome 120+ / Edge 120+)
  └─ React SPA (Vite 构建)
      ├─ 视图层 (Dashboard/项目详情/设置等)
      ├─ 组件层 (60+ React 组件)
      └─ 服务层
          ├─ AI 服务 (多提供商适配、智能路由、模型管理)
          ├─ 剧本解析引擎 (五阶段解析、质量评估、一致性检查)
          ├─ 关键帧服务 (分镜拆分、参考图生图)
          ├─ 视频生成服务 (图生视频、文生视频)
          ├─ 任务队列 (并发控制、失败重试、状态监控)
          └─ 缓存系统 (多层缓存、Token 优化)
              ↓
      File System Access API
              ↓
      本地文件系统 (projects/、assets/)
```

## 环境准备

- **Node.js**: v18+
- **浏览器**: Chrome 120+ / Edge 120+（需要支持 File System Access API）

## 快速开始

```bash
# 1. 克隆项目
git clone https://github.com/heyingfer09072002/texttovideoAI.git
cd texttovideoAI

# 2. 安装依赖
npm install

# 3. 启动开发服务器
npm run dev
```

启动后访问 `http://localhost:3000`，选择本地文件夹作为工作区即可开始使用。

## 开发指南

### 常用命令

```bash
# 启动开发服务器
npm run dev

# 类型检查
npm run type-check

# 构建生产版本
npm run build

# 预览构建结果
npm run preview

# 代码检查
npm run lint

# 自动修复代码
npm run lint:fix

# 格式化代码
npm run format

# 运行测试
npm run test
```

### 环境变量

如需配置环境变量，创建 `.env` 文件：

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

## 开发规范

### 组件开发规范
- 组件使用 PascalCase 命名
- 服务使用 camelCase 命名
- 所有 HeroUI Select 组件必须提供 label 或 aria-label
- 禁止提交包含 API 密钥的代码
- 使用 TypeScript 严格模式

### Git 提交规范

```
feat: 新功能
fix: 修复问题
docs: 文档更新
style: 代码格式调整
refactor: 重构
test: 测试相关
chore: 构建/工具相关
```

## 常见问题

### Q: 为什么需要选择本地文件夹？

A: 采用 Local-First 架构，通过 File System Access API 直接读写本地文件，确保数据存储在本地，不会上传到任何云端服务器，最大程度保障数据隐私。

### Q: 支持哪些 AI 提供商？

A: 目前已集成火山引擎（Doubao/SeedEdit/HiDream）、Vidu、ModelScope。同时支持 OpenAI 协议兼容的自定义模型。

### Q: API 密钥安全吗？

A: API 密钥仅存储在浏览器本地存储（LocalStorage）中，不会被上传到任何服务器。

## 开源协议

本项目采用 [MIT 协议](LICENSE) 开源。

## 贡献指南

欢迎提交 Issue 和 Pull Request！

---

<p align="center">
  Made with ❤️ by Miaoshou AI Team
</p>
