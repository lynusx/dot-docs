---
title: Matrix4Tween
slug: Matrix4Tween-class
---

两个 [Matrix4] 之间的插值。

这个类将 [Tween<Matrix4>] 的插值特化为适用于变换矩阵。

目前这个类仅适用于平移变换。

关于如何使用插值对象的讨论见 [Tween]。

## 构造函数

### new

```dart
Matrix4Tween({T? begin, T? end})
```

创建一个 [Matrix4] tween。

[begin] 和 [end] 属性在该 tween 首次使用之前必须非空，但如果这些值将在之后再填入，构造函数的参数可以为 null。
