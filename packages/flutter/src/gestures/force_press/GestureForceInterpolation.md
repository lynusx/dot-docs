---
title: GestureForceInterpolation
slug: GestureForceInterpolation-typedef
---

```dart
typedef GestureForceInterpolation =
    double Function(double pressureMin, double pressureMax, double pressure)
```

[ForcePressGestureRecognizer] 用于将设备原始压力值（结合设备的最小压力值和最大压力值）插值转换为 `[0, 1]` 范围内数值的回调签名。
