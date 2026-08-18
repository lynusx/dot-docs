---
title: tan
slug: tan-function
---

```dart
double tan(num radians)
```

将 [radians] 转换为 [double] 并返回该值的正切值。

正切函数等价于 `sin(radians)/cos(radians)`，当 `cos(radians)` 等于零时可能为无穷大（正或负）。如果 [radians] 不是有限数，则结果为 NaN。
