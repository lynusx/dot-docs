---
title: FractionalOffsetTween
slug: FractionalOffsetTween-class
---

两个分数偏移量之间的插值。

此类将 [Tween<FractionalOffset>] 的插值专门化，使其适用于分数偏移量。

关于如何使用插值对象，参见 [Tween]。

另请参阅：

- [AlignmentTween]，用于在两个 [Alignment] 对象之间进行插值。

## 构造函数

### new

```dart
FractionalOffsetTween({T? begin, T? end})
```

创建一个分数偏移补间（fractional offset tween）。

[begin] 和 [end] 属性可以为 null；null 值被视为居中。

## 实例方法

### lerp

```dart
FractionalOffset? lerp(double t)
```

override
返回该变量在给定动画时钟值下的值。
