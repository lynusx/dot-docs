---
title: FrameCallback
slug: FrameCallback-typedef
---

```dart
typedef FrameCallback = void Function(Duration duration)
```

[PlatformDispatcher.onBeginFrame] 的签名。

`duration` 参数是当前帧间隔开始的时间点，以自某个纪元（epoch）起的时长表示。所有帧使用的纪元都相同，但可能与 [DateTime] 的纪元不一致。

对于帧编号 `a` 小于帧编号 `b` 的任意两帧 `a` 和 `b`，`a` 的 duration 参数值会小于或等于 `b` 的 duration 参数值。
