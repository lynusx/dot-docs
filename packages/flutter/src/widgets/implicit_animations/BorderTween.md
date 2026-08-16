---
title: BorderTween
slug: BorderTween-class
---

两个 [Border] 之间的插值。

这个类将 [Tween<Border>] 的插值特化为使用 [Border.lerp]。

关于如何使用插值对象的讨论见 [Tween]。

## 构造函数

### new

```dart
BorderTween({T? begin, T? end})
```

创建一个 [Border] tween。

[begin] 和 [end] 属性可以为 null；null 值会被视为没有边框。

## 实例方法

### lerp

```dart
Border? lerp(double t)
```

override
返回该变量在给定动画时钟值下的值。
