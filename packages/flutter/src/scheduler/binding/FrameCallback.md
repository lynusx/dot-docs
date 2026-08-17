---
title: FrameCallback
slug: FrameCallback-typedef
---

```dart
typedef FrameCallback = void Function(Duration timeStamp)
```

调度器发出的帧相关回调的函数签名。

`timeStamp` 是自调度器纪元（epoch）起始以来经过的毫秒数。可用 timeStamp 来确定动画时间线应推进多少，从而使系统中的所有动画都同步到一个共同的时间基准上。
