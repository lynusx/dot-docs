---
title: nearEqual
slug: nearEqual-function
---

```dart
bool nearEqual(double? a, double? b, double epsilon)
```

判断两个双精度浮点数是否在给定距离内相互接近。

`epsilon` 参数必须为正数且不能为 null。`a` 和 `b` 参数可以为 null。只有当两者都为 null 时，才视为彼此近似相等。
