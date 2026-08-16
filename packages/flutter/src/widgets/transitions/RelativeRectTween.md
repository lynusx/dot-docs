---
title: RelativeRectTween
slug: RelativeRectTween-class
---

在两个相对矩形之间进行插值。

本类特化了 [Tween<RelativeRect>] 的插值方式，使用 [RelativeRect.lerp] 来实现。

关于如何使用插值对象的讨论，参见 [Tween]。

## 构造函数

### new

```dart
RelativeRectTween({T? begin, T? end})
```

创建一个 [RelativeRect] 补间动画（tween）。

[begin] 和 [end] 属性均可为空值（null）；空值会被视为 [RelativeRect.fill]。

## 实例方法

### lerp

```dart
RelativeRect lerp(double t)
```

override
返回该变量在给定动画时钟值时所处的值。
