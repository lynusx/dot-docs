---
title: TimelineRecorder
slug: TimelineRecorder-enum
---

VM 支持的时间线记录器类型。

## 枚举值

### perfetto

基于 [Perfetto](https://ui.perfetto.dev) 的 protobuf 格式。

同时支持性能分析数据和追踪数据。

其 scheme 参见 [Perfetto 文档](https://perfetto.dev/docs/reference/trace-packet-proto)。

### chrome

Chrome 的 JSON 格式，可通过 [Catapult](chrome://tracing) 查看。

仅支持追踪数据。

其 scheme 描述参见[此处](https://docs.google.com/document/d/1CvAClvFfyA5R-PhYUmn5OOQtYMH4h6I0nSsKchNAySU/preview?tab=t.0)。

### systrace

发出特定平台的时间线事件。

- 在 Linux 和 Android 上，即写入 [ftrace](https://docs.kernel.org/trace/ftrace.html) 缓冲区。
- 在 Mac OS X 上，使用 [signposts](https://developer.apple.com/documentation/os/recording-performance-data)。
- 在 Fuchsia 上，使用 [Fuchsia 追踪系统](https://fuchsia.dev/fuchsia-src/concepts/kernel/tracing-system)。
- Windows 不支持。
