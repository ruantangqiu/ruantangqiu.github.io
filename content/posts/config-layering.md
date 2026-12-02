---
title: "配置系统设计：从环境变量到分层合并"
date: 2025-03-02
draft: false
description: "一个服务只要活得够久，配置就一定会失控。这篇整理了我用过的三种方案，以及最后为什么选择分层合并。"
summary: "配置不是「读一下 YAML」这么简单，它决定了服务能不能被安全地改。"
tags: ["架构", "Go", "工程实践"]
categories: ["工程"]
showtoc: true
---

## 配置为什么会失控

刚开始写服务时，配置就是一个 `config.yaml`。半年后它变成了：

- 3 个环境 × 4 套配置
- 环境变量覆盖了 YAML 里的值，但没人知道是哪一层生效
- 有个字段只在北京集群生效，靠 `if region == "cn-north"` 硬编码在代码里
- 新增一个配置项，要同时改 6 个文件

问题的本质不是「配置太多」，而是**优先级不明确**。

## 三种常见方案

### 1. 纯环境变量

12-Factor 推荐的做法。优点是与编排系统天然契合，Kubernetes 里就是个 `env` 列表。

缺点也很明显：**表达不了结构**。一个嵌套的限流规则写成环境变量会变成
`RATE_LIMIT_ROUTES_0_MATCH_PATH=/api/v1/*`，可读性直接归零，而且无法做类型校验。

### 2. 纯配置文件

用一个 YAML 管所有东西，环境之间用不同文件区分。

好处是结构清晰、可以进 Git 做 diff；坏处是**密钥不能进 Git**，且改一个值要重新发版。

### 3. 分层合并（最终选择）

顺序从低到高：

```text
默认值（代码里）
  → config/base.yaml          # 所有环境共享
    → config/{env}.yaml       # 环境差异
      → 环境变量               # 密钥、临时覆盖
        → 命令行参数           # 调试用
```

后面的层覆盖前面的层，**只允许覆盖已存在的键**（避免拼写错误悄悄生效）。

## 实现要点

用 `koanf` 或 `viper` 都能做，核心是三件事：

```go
// 1. 按顺序加载，后者覆盖前者
for _, src := range sources {
    if err := k.Load(src.provider, src.parser); err != nil {
        return nil, fmt.Errorf("load %s: %w", src.name, err)
    }
}

// 2. 严格模式：未知字段直接报错
if err := k.UnmarshalWithConf("", &cfg, koanf.UnmarshalConf{
    Tag: "yaml",
    DecoderConfigOption: func(c *mapstructure.DecoderConfig) {
        c.ErrorUnused = true
    },
}); err != nil {
    return nil, err
}
```

### 为什么严格模式很重要

线上最贵的 bug 之一，是把 `timeout: 30s` 写成 `timeout: 30`（单位丢失），
服务静默地用了 30 纳秒超时。严格模式 + 强类型（用 `time.Duration`）能在启动时就拦住它。

## 热更新要不要做

做过一次，结论是：**只有少数配置值得热更新**。

值得的：限流阈值、日志级别、开关类 feature flag。
不值得的：监听端口、数据库连接串、TLS 证书路径。

判断标准很简单——**改了它，需要重建哪些资源？** 如果答案是「一个原子变量」，就热更新；
如果是「一个连接池」，就老老实实滚动发布。

## 一个被低估的细节：打印生效配置

启动时把最终合并后的配置（脱敏后）打到日志里，能省掉大量「为什么线上行为和本地不一样」的排查时间。

```go
log.Info("config loaded", "source", src.name, "config", cfg.Redacted())
```

代价是一点点日志量，收益是排障时少问十次「你改的是哪个环境」。

## 小结

配置系统的设计目标不是「灵活」，而是**可预测**：
给定一组输入，任何人（包括三个月后的你）都能推导出最终生效的值。
