---
title: "Pulse"
date: 2025-09-18
weight: 1
draft: false
description: "轻量级服务健康巡检与告警平台，单二进制部署，5 分钟接入手上的任意服务。"
cover:
  image: "/images/projects/pulse.png"
  alt: "Pulse 项目封面"
tech:
  - Go
  - Prometheus
  - React
  - PostgreSQL
  - Docker
source: "https://github.com/ruantangqiu/pulse"
demo: "https://pulse-demo.ruantangqiu.dev"
status: "活跃维护"
featured: true
tags: ["Go", "可观测性", "开源"]
showtoc: true
---

## 它解决什么问题

小团队往往没有专职 SRE —— 服务挂了两小时才被发现是常态。Pulse 的目标很单纯：
**把「服务是否活着、是否变慢、证书什么时候过期」这三件事，用一个二进制解决掉。**

不需要 Prometheus、不需要 Grafana、不需要写一行配置文件：

```bash
pulse init --config pulse.yaml
pulse serve --port 9090
```

## 核心能力

- **主动探测**：HTTP / TCP / ICMP / gRPC 四类探针，支持自定义断言与重试策略
- **指标聚合**：内置 P50 / P95 / P99 延迟统计，滚动窗口无需外部时序库
- **告警路由**：Webhook、企业微信、Slack、邮件，支持静默期与升级策略
- **零依赖存储**：默认落地到内嵌 SQLite，数据量大时可切 PostgreSQL
- **单页控制台**：React + Vite 构建，编译进二进制，`go install` 后开箱即用

## 技术选型

| 层 | 选择 | 理由 |
|---|---|---|
| 探测调度 | Go + 时间轮 | 十万级探针下内存占用可控 |
| 存储 | SQLite → PostgreSQL | 默认零运维，规模上来了能平滑迁移 |
| 前端 | React + TanStack Query | 轮询场景下缓存与重试逻辑最省事 |
| 发布 | GoReleaser + Docker | 一次 tag 出全平台产物 |

## 踩过的坑

1. **时间轮精度**：最初用 `time.Ticker` 每秒扫全表，5000 个探针时 CPU 直接打满；改成层级时间轮后降到 3%。
2. **告警风暴**：一个网关抖动触发了 400 条告警。后来加了「同指纹 5 分钟聚合 + 指数退避」。
3. **证书检测**：`tls.Dial` 不校验证书也能拿到 `NotAfter`，但要记得设置超时，否则会挂住。

## 后续计划

- [ ] 支持分布式探针（多地域拨测）
- [ ] 增加 SLO / 错误预算视图
- [x] 支持告警静默期
