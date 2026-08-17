---
title: AlignmentTween
slug: AlignmentTween-class
---

两个对齐方式之间的插值。

此类将 [Tween<Alignment>] 的插值专门化，使其适用于对齐方式。

关于如何使用插值对象，参见 [Tween]。

另请参阅：

- [AlignmentGeometryTween]，用于在两个 [AlignmentGeometry] 对象之间进行插值。

## 构造函数

### new

```dart
AlignmentTween({T? begin, T? end})
```

创建一个分数偏移补间（fractional offset tween）。

[begin] 和 [end] 属性可以为 null；null 值被视为居中。

## 实例方法

### lerp

```dart
Alignment lerp(double t)
```

override
返回该变量在给定动画时钟值下的值。
