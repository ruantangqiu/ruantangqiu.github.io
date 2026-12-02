---
title: "Ledgerly"
date: 2024-07-09
weight: 4
draft: false
description: "本地优先的记账工具：数据只存自己设备，自动分类、月度报表、多币种换算。"
cover:
  image: "/images/projects/ledgerly.png"
  alt: "Ledgerly 项目封面"
tech:
  - Flutter
  - Dart
  - SQLite
  - Python
source: "https://github.com/ruantangqiu/ledgerly"
status: "维护中"
featured: false
tags: ["Flutter", "效率工具"]
showtoc: false
---

## 起因

市面上的记账 App 要么要注册账号、要么把数据传到云端，要么广告比账目还多。
我只是想知道这个月钱花哪了，不想顺便把消费习惯送给别人。

## 设计原则

- **本地优先**：数据存在 SQLite，可选 WebDAV 自建同步
- **零注册**：打开即用，不收集任何设备信息
- **可导出**：任意时刻导出 CSV / JSON，不被绑架

## 功能

- 手动记账 + 快捷模板
- 基于规则的自动分类（按商户名 / 金额区间 / 时间段）
- 月度、年度报表，支持自定义分类维度
- 多币种，汇率每日从公开接口拉取并缓存

## 技术细节

界面用 Flutter 一套代码跑 Android / iOS / 桌面端。分类规则引擎最初写在 Dart 里，
后来发现规则一多性能就垮，于是用 Rust 重写了一版 FFI 扩展 —— 单次分类从 8ms 降到 0.3ms。

## 一点反思

这个项目最大的收获不是技术，而是**克制**：能不加的功能就不加。
做了一年，仍然只有一个主界面，但打开率比之前用的商业 App 高得多。
