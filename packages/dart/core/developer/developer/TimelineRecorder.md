---
title: TimelineRecorder
slug: TimelineRecorder-enum
---

Types of timeline recorders supported by the VM.

## 枚举值

### perfetto

[Perfetto](https://ui.perfetto.dev)'s protobuf based format.

Supports both profiling and tracing data.

Scheme is available in [Perfetto docs](https://perfetto.dev/docs/reference/trace-packet-proto).

### chrome

Chrome's JSON based format viewable by [Catapult](chrome://tracing).

Supports only tracing data.

Scheme is described in [here](https://docs.google.com/document/d/1CvAClvFfyA5R-PhYUmn5OOQtYMH4h6I0nSsKchNAySU/preview?tab=t.0).

### systrace

Emits platform specific timeline events.

- On Linux and Android this means writing events into [ftrace](https://docs.kernel.org/trace/ftrace.html) buffer.
- On Mac OS X this uses [signposts](https://developer.apple.com/documentation/os/recording-performance-data).
- On Fuchsia it uses [Fuchsia tracing system](https://fuchsia.dev/fuchsia-src/concepts/kernel/tracing-system).
- Not supported on Windows.
