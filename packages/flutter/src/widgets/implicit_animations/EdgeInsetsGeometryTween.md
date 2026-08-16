---
title: EdgeInsetsGeometryTween
slug: EdgeInsetsGeometryTween-class
---

两个 [EdgeInsetsGeometry] 之间的插值。

这个类将 [Tween<EdgeInsetsGeometry>] 的插值特化为使用 [EdgeInsetsGeometry.lerp]。

关于如何使用插值对象的讨论见 [Tween]。

另请参阅：

- [EdgeInsetsTween]，在两个 [EdgeInsets] 对象之间插值。

## 构造函数

### new

```dart
EdgeInsetsGeometryTween({T? begin, T? end})
```

创建一个 [EdgeInsetsGeometry] tween。

[begin] 和 [end] 属性可以为 null；null 值会被视为没有内边距的 [EdgeInsetsGeometry]。

## 实例方法

### lerp

```dart
EdgeInsetsGeometry lerp(double t)
```

override
返回该变量在给定动画时钟值下的值。
