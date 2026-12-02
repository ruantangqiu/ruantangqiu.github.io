---
title: "Go 服务优雅退出的几个坑"
date: 2025-08-14
draft: false
description: "从一次线上 502 说起：信号处理、连接 draining、后台任务收尾，每一步都可能让「优雅」变成「不优雅」。"
summary: "线上发布时那 3 秒的 502，多半不是流量问题，而是退出顺序错了。"
tags: ["Go", "后端", "线上问题"]
categories: ["工程"]
showtoc: true
---

## 现象

每次发布，总有一小撮请求返回 502，持续 2~3 秒。滚动更新配置看起来很标准：
`maxUnavailable: 0`、`readinessProbe` 也配了，按道理不该有失败请求。

排查下来，问题不在 Kubernetes，而在进程退出那几百毫秒。

## 最常见的错误写法

```go
func main() {
    srv := &http.Server{Addr: ":8080", Handler: mux}
    go srv.ListenAndServe()

    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    srv.Shutdown(ctx)
}
```

看起来没问题，但它有至少四个隐患：

1. **`ListenAndServe` 的错误被忽略**，端口占用时进程静默无响应
2. **收到信号后立刻停止接受新连接**，但 Pod 还没从 Service 的 Endpoints 里摘掉
3. **后台任务（消息消费、定时任务）没有任何收尾**
4. **`Shutdown` 返回后进程立刻退出**，日志、trace 的缓冲可能还没刷出去

## 坑一：先摘流量，再退出

Kubernetes 在 Pod 变为 `Terminating` 时，会**并行**做两件事：给容器发 SIGTERM、从 Endpoints 摘除。
两者没有先后保证，因此常常出现「信号已经收到，但还有新请求打进来」。

标准解法是加一个 `preStop` 延迟，或者让进程自己「先等一会儿再关监听」：

```yaml
lifecycle:
  preStop:
    exec:
      command: ["sleep", "5"]
```

我更倾向在进程内部处理，不依赖编排层：

```go
<-quit
time.Sleep(3 * time.Second) // 等 Endpoint 摘除生效
shutdownCtx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
defer cancel()
```

代价是发布慢 3 秒，换来的是零失败请求，值。

## 坑二：`Shutdown` 不会等 handler 里的 goroutine

`srv.Shutdown` 只等待**已经进入 handler 且未返回**的请求。如果你在 handler 里起了 goroutine
异步处理（比如写日志、发消息），这些 goroutine 不受它管辖，进程退出时会被直接砍掉。

正确做法是用 `errgroup` 或 `sync.WaitGroup` 显式管理：

```go
var wg sync.WaitGroup
wg.Add(1)
go func() {
    defer wg.Done()
    consumeMessages(ctx) // ctx 来自 signal.NotifyContext
}()

<-ctx.Done()
wg.Wait() // 等后台任务自己收尾
```

## 坑三：`context` 传错了地方

很多代码把 `context.Background()` 一路传到底层，导致关停信号传不到 DB 查询、HTTP 调用里，
`Shutdown` 只能干等到超时。

改成用 `signal.NotifyContext` 生成根 context，再逐层往下传：

```go
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()
```

## 最终的退出顺序

```text
SIGTERM
  └─► 停止接受新连接（先 sleep 等 Endpoints 摘除）
        └─► srv.Shutdown(ctx)  ← 等存量请求
              └─► 通知后台任务 ctx.Done()
                    └─► wg.Wait()  ← 等消费、刷盘、上报
                          └─► 关闭 DB / MQ 连接
                                └─► exit 0
```

顺序错了，前面所有努力都会打折。写完这段代码后，我加了一个混沌测试：
发布过程中持续打流量，统计非 2xx 比例，现在是 0。

## 小结

「优雅退出」这个词容易让人以为是个开关，其实它是一串**有严格顺序的收尾动作**。
把它当成业务流程来设计，而不是当成框架提供的一个方法，问题就少了一大半。
