---
title: DecorationTween
slug: DecorationTween-class
---

两个 [Decoration] 之间的插值。

这个类将 [Tween<BoxConstraints>] 的插值特化为使用 [Decoration.lerp]。

对于知道如何通过 [ShapeDecoration.lerpTo] 或 [ShapeDecoration.lerpFrom] 相互插值的 [ShapeDecoration]，这会产生 decoration 之间的平滑插值。

另请参阅：

- [Tween]，其中讨论了如何使用插值对象。
- [ShapeDecoration]、[RoundedRectangleBorder]、[CircleBorder] 和 [StadiumBorder]，这些是可以平滑插值的形状边框示例。
- [BoxBorder]，一种只能在其他 [BoxBorder] 之间平滑插值的边框。

## 构造函数

### new

```dart
DecorationTween({T? begin, T? end})
```

创建一个 decoration tween。

[begin] 和 [end] 属性可以为 null。如果两者都为 null，结果始终为 null。如果 [end] 非空，则使用其插值逻辑（通过 [Decoration.lerpTo]）。否则，使用 [begin] 的插值逻辑（通过 [Decoration.lerpFrom]）。

## 实例方法

### lerp

```dart
Decoration lerp(double t)
```

override
返回该变量在给定动画时钟值下的值。
