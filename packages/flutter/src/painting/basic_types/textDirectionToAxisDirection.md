---
title: textDirectionToAxisDirection
slug: textDirectionToAxisDirection-function
---

```dart
AxisDirection textDirectionToAxisDirection(
  TextDirection textDirection,
)
```

返回给定 [TextDirection] 下阅读所沿的 [AxisDirection]。

具体来说，对 [TextDirection.rtl] 返回 [AxisDirection.left]，对 [TextDirection.ltr] 返回 [AxisDirection.right]。
