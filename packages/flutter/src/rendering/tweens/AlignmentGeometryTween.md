---
title: AlignmentGeometryTween
slug: AlignmentGeometryTween-class
---

两个 [AlignmentGeometry] 之间的插值。

此类将 [Tween<AlignmentGeometry>] 的插值专门化，使其适用于对齐方式。

关于如何使用插值对象，参见 [Tween]。

另请参阅：

- [AlignmentTween]，用于在两个 [Alignment] 对象之间进行插值。

## 构造函数

### new

```dart
AlignmentGeometryTween({T? begin, T? end})
```

创建一个分数偏移几何补间（fractional offset geometry tween）。

[begin] 和 [end] 属性可以为 null；null 值被视为居中。

## 实例方法

### lerp

```dart
AlignmentGeometry? lerp(double t)
```

override
返回该变量在给定动画时钟值下的值。
