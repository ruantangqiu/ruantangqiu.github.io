---
title: "Atrium"
date: 2025-05-06
weight: 2
draft: false
description: "把 Markdown 仓库变成团队知识库：全文检索、权限分级、增量构建，一条命令上线。"
cover:
  image: "/images/projects/atrium.png"
  alt: "Atrium 项目封面"
tech:
  - TypeScript
  - Vite
  - MDX
  - Cloudflare Workers
  - SQLite
source: "https://github.com/ruantangqiu/atrium"
demo: "https://atrium-demo.ruantangqiu.dev"
status: "活跃维护"
featured: true
tags: ["TypeScript", "文档工程"]
showtoc: true
---

## 背景

团队文档散落在飞书、Notion、仓库 README 和某人的本地笔记里。Atrium 的想法是：
**文档就应该和代码一起被 Review、一起被版本化**，但阅读体验不能像在看源码。

## 特点

- **Git 即 CMS**：分支即草稿，PR 即审核，合并即发布
- **增量构建**：只重建被改动的页面，2000 页规模首次 40s、增量 < 1.5s
- **全文检索**：构建期生成索引，前端 Orama 检索，无需后端服务
- **权限分级**：基于目录的可见性规则，配合 Edge 函数做鉴权
- **MDX 组件**：可以在文档里嵌交互式 Demo，而不是贴一堆截图

## 架构

```text
content/ ──┐
           ├─► build (Vite + MDX) ──► static assets ──► Workers/CDN
theme/   ──┘           │
                       └─► search-index.json
```

构建流程刻意做成「纯静态 + 边缘函数」的组合：99% 的读请求命中 CDN，
只有涉及权限的请求才会打到 Worker，成本比 SSR 方案低一个数量级。

## 一些取舍

- **为什么不用现成的 Docusaurus / VitePress？** 试过，定制权限和构建缓存都要 fork 主题，维护成本反而更高。
- **为什么检索放在前端？** 文档总量可控（< 20MB 索引），换成服务端检索会引入部署复杂度。
- **增量构建的代价**：需要维护一份构建缓存清单，缓存失效逻辑是这个项目里最容易出 bug 的地方。

## 使用

```bash
npx create-atrium@latest my-docs
cd my-docs && npm run dev
```
