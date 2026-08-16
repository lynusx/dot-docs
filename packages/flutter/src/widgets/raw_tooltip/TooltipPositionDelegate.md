---
title: TooltipPositionDelegate
slug: TooltipPositionDelegate-typedef
---

```dart
typedef TooltipPositionDelegate =
    Offset Function(TooltipPositionContext context)
```

用于计算 tooltip 位置的函数签名。

[TooltipPositionContext] 包含定位该 tooltip 所需的全部信息，包括目标位置、尺寸、偏移量以及定位偏好。

返回从浮层左上角到 tooltip 左上角的偏移量。

另请参阅：

- [TooltipPositionContext]，包含定位所需的参数。
