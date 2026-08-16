---
title: BorderRadiusTween
slug: BorderRadiusTween-class
---

两个 [BorderRadius] 之间的插值。

这个类将 [Tween<BorderRadius>] 的插值特化为使用 [BorderRadius.lerp]。

关于如何使用插值对象的讨论见 [Tween]。

## 构造函数

### new

```dart
BorderRadiusTween({T? begin, T? end})
```

创建一个 [BorderRadius] tween。

[begin] 和 [end] 属性可以为 null；null 值会被视为直角（即没有圆角半径）。

## 实例方法

### lerp

```dart
BorderRadius? lerp(double t)
```

override
返回该变量在给定动画时钟值下的值。
