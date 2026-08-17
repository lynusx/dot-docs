---
title: TimingsCallback
slug: TimingsCallback-typedef
---

```dart
typedef TimingsCallback = void Function(List<FrameTiming> timings)
```

[PlatformDispatcher.onReportTimings] 的签名。

{@template dart.ui.TimingsCallback.list}
此回调接收一个 [FrameTiming] 列表，因为它不一定会在每一帧之后立即触发。相反，Flutter 会尝试将多帧批量处理，一次性发送它们的所有计时信息，以降低开销（此功能在 release 模式下可用）。该列表按时间升序排列（最早的帧在前）。即使没有更晚的帧可供批处理，任意一帧的计时信息也会在大约 1 秒内（profile/debug 模式下为 100ms）发送出去。第一帧的计时信息会立即发送，不做批处理。
{@endtemplate}
