---
title: clampDouble
slug: clampDouble-function
---

```dart
double clampDouble(double x, double min, double max)
```

与 [num.clamp] 功能相同，但针对非空 [double] 做了优化。

由于避免了多态、装箱以及针对浮点数的特殊情况处理，因此速度更快。
