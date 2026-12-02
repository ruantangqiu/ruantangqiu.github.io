---
title: "cli-forge"
date: 2024-11-22
weight: 3
draft: false
description: "用 Rust 写的脚手架生成器：一套模板，同时产出 CLI、库和 GitHub Actions 工作流。"
cover:
  image: "/images/projects/cli-forge.png"
  alt: "cli-forge 项目封面"
tech:
  - Rust
  - Clap
  - Tera
  - Cargo
source: "https://github.com/ruantangqiu/cli-forge"
status: "稳定"
featured: false
tags: ["Rust", "开发者工具"]
showtoc: false
---

## 为什么又造一个脚手架

每次开新项目，前 30 分钟都在做同样的事：目录结构、CI、license、lint 配置。
用过 `cargo generate`，但它对「多语言混合模板」和「条件片段」的支持不够顺手。

`cli-forge` 做了三件事：

1. **模板即仓库**：模板就是一个普通 git 仓库，可以版本化、可以 PR
2. **条件渲染**：`if feature == "cli"` 这样的表达式直接写在文件路径和内容里
3. **后置钩子**：生成完成后自动跑 `cargo fmt`、`npm i`、`git init` 等命令

```bash
forge new my-tool --template rust-cli --var "license=MIT" --hook
```

## 实现要点

- 用 `Tera` 做模板引擎，语法接近 Jinja2，上手成本低
- 文件路径本身也参与渲染：`{% if cli %}src/main.rs{% endif %}` 这种路径会被正确跳过
- 生成速度：冷启动 60ms 左右，比 Node 写的同类工具快一个数量级

## 数据

| 指标 | 数值 |
|---|---|
| 二进制体积 | 4.1 MB |
| 冷启动耗时 | ~60 ms |
| 内置模板 | 8 套 |
| 被用于 | 内部 20+ 仓库 |
