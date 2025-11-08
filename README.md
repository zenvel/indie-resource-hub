# Indie Resource Hub - 独立开发者资源库

> 本项目是《独立开发全栈系列》的主线项目，从 v0.1 逐步迭代到 v2.0 生产级应用。

## 🎯 项目简介

独立开发者资源库是一个收集、分享独立开发相关资源的平台，包括：
- 🛠️ 开发工具推荐
- 📚 学习资源
- 💻 开源项目
- 👥 社区链接

## 📦 版本说明

本项目随《独立开发全栈系列》逐步迭代，使用 Git tags 标记每个阶段：

| 版本 | 阶段 | 功能 | 状态 |
|------|------|------|------|
| **v0.1** | 阶段一 | 静态资源展示 | 🚧 开发中 |
| **v0.2** | 阶段二 | 多页面路由 + SEO | 📋 规划中 |
| **v0.3** | 阶段三 | 后端集成 + 认证 | 📋 规划中 |
| **v1.0** | 阶段四 | 完整功能 | 📋 规划中 |
| **v2.0** | 阶段五 | 生产优化 | 📋 规划中 |

## 🚀 技术栈

本项目基于以下版本开发（2025 年 11 月）：

| 技术栈 | 版本 | 说明 |
|--------|------|------|
| Next.js | 15.0.3 | App Router |
| React | 18.3.1 | Server Components |
| Supabase | 2.39.0 | 数据库 + 认证 |
| Tailwind CSS | 3.4.0 | 样式框架 |
| TypeScript | 5.3.3 | 类型系统 |

⚠️ **重要**: 如果你使用更高版本，部分 API 可能有变化。建议参考 [版本差异对比](docs/version-comparison.md)。

## 📂 项目结构

```
indie-resource-hub/
├── app/                    # Next.js App Router
│   ├── layout.tsx         # 根布局
│   ├── page.tsx           # 首页
│   ├── resources/         # 资源相关页面
│   ├── categories/        # 分类页面
│   └── about/             # 关于页面
├── components/            # React 组件
│   ├── ResourceCard.tsx   # 资源卡片
│   ├── ResourceList.tsx   # 资源列表
│   ├── FilterBar.tsx      # 筛选栏
│   └── Header.tsx         # 导航栏
├── lib/                   # 工具函数
│   ├── data.ts           # 数据相关
│   ├── supabase.ts       # Supabase 客户端（v0.3+）
│   └── types.ts          # TypeScript 类型
├── public/               # 静态资源
├── docs/                 # 项目文档
│   ├── v0.1-static.md    # v0.1 版本说明
│   ├── v0.2-routing.md   # v0.2 版本说明
│   ├── v0.3-backend.md   # v0.3 版本说明
│   ├── v1.0-fullstack.md # v1.0 版本说明
│   └── v2.0-production.md# v2.0 版本说明
└── README.md             # 项目说明

```

## 🏃 快速开始

### 前置要求

- Node.js 18.17 或更高版本
- npm 或 pnpm 或 yarn

### 安装依赖

```bash
# 克隆仓库
git clone https://github.com/yourusername/indie-resource-hub.git
cd indie-resource-hub

# 安装依赖
npm install
# 或
pnpm install
```

### 环境变量配置

```bash
# 复制环境变量模板
cp .env.example .env.local

# 编辑 .env.local，填入你的配置
# NEXT_PUBLIC_SUPABASE_URL=your-project-url       # v0.3+ 需要
# NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key     # v0.3+ 需要
```

### 运行开发服务器

```bash
npm run dev
# 或
pnpm dev
```

打开 [http://localhost:3000](http://localhost:3000) 查看效果。

## 📚 学习路径

本项目随《独立开发全栈系列》逐步迭代，每个版本对应一个阶段的学习内容：

### v0.1 - 静态资源展示（阶段一）

**学习目标**: 掌握 React 基础和组件化开发

**功能**:
- ✅ 资源卡片组件
- ✅ 资源列表展示
- ✅ 分类筛选
- ✅ 搜索功能
- ✅ 响应式布局

**教程**:
- [1.1 React 核心概念](链接待补充)
- [1.2 组件化开发思维](链接待补充)
- [1.3 状态管理和数据流](链接待补充)
- [1.4 资源库 v0.1 实战](链接待补充)

**查看此版本代码**:
```bash
git checkout v0.1-阶段1
```

### v0.2 - 多页面路由（阶段二）

**学习目标**: 深入 Next.js App Router 和 SEO 优化

**功能**:
- ✅ 资源详情页（动态路由）
- ✅ 分类页面
- ✅ 统一导航和布局
- ✅ SEO 配置（Metadata、Sitemap）

**教程**:
- [2.1 App Router 全解析](链接待补充)
- [2.2 布局系统和导航](链接待补充)
- [2.3 数据获取和渲染](链接待补充)
- [2.4 SEO 配置和优化](链接待补充)
- [2.5 资源库 v0.2 实战](链接待补充)

**查看此版本代码**:
```bash
git checkout v0.2-阶段2
```

### v0.3 - 后端集成（阶段三）

**学习目标**: 掌握 Supabase 和全栈开发

**功能**:
- ✅ 数据库设计和创建
- ✅ 用户注册/登录
- ✅ 数据 CRUD 操作
- ✅ Row Level Security（数据隔离）
- ✅ 收藏功能

**教程**:
- [3.1 Supabase 快速上手](链接待补充)
- [3.2 数据库设计和建模](链接待补充)
- [3.3 数据 CRUD 操作](链接待补充)
- [3.4 用户认证系统](链接待补充)
- [3.5 Row Level Security](链接待补充)

**查看此版本代码**:
```bash
git checkout v0.3-阶段3
```

### v1.0 - 完整功能（阶段四）

**学习目标**: 完成可上线的 SaaS 产品

**功能**:
- ✅ 用户提交资源（UGC）
- ✅ 收藏和个人中心
- ✅ UX 优化和错误处理
- ✅ 部署到 Vercel

**教程**:
- [4.1 需求梳理和技术选型](链接待补充)
- [4.2 核心功能实现](链接待补充)
- [4.3 用户体验优化](链接待补充)
- [4.4 部署上线和监控](链接待补充)

**查看此版本代码**:
```bash
git checkout v1.0-阶段4
```

### v2.0 - 生产优化（阶段五）

**学习目标**: 优化到生产级别

**功能**:
- ✅ 性能优化（代码分割、图片优化、缓存）
- ✅ SEO 深度优化（结构化数据）
- ✅ 监控和分析（Analytics）

**教程**:
- [5.1 性能优化实战](链接待补充)
- [5.2 SEO 深度优化](链接待补充)
- [5.3 从 0 到 1 复盘](链接待补充)

**查看此版本代码**:
```bash
git checkout v2.0-阶段5
```

## 🌳 Git 分支策略

- `main`: 最新稳定版本（v2.0）
- 使用 Git tags 标记每个阶段的快照

查看所有版本:
```bash
git tag -l
```

切换到特定版本:
```bash
git checkout v0.1-阶段1
git checkout v0.2-阶段2
# ...
```

## 🚀 部署

### Vercel 一键部署

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/yourusername/indie-resource-hub)

### 手动部署

```bash
# 构建生产版本
npm run build

# 本地预览生产版本
npm start
```

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License

## 🔗 相关链接

- [系列导读](链接待补充) - 了解系列定位和学习路径
- [学习资源导航](链接待补充) - 100+ 优质学习资源
- [支线练习项目](https://github.com/yourusername/indie-fullstack-practice) - 配套练习项目

---

**系列**: 独立开发全栈速成
**作者**: Barry
**创建日期**: 2025-11-07
