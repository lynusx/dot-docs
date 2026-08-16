---
title: EdgeInsetsTween
slug: EdgeInsetsTween-class
---

两个 [EdgeInsets] 之间的插值。

这个类将 [Tween<EdgeInsets>] 的插值特化为使用 [EdgeInsets.lerp]。

关于如何使用插值对象的讨论见 [Tween]。

另请参阅：

- [EdgeInsetsGeometryTween]，在两个 [EdgeInsetsGeometry] 对象之间插值。

## 构造函数

### new

```dart
EdgeInsetsTween({T? begin, T? end})
```

创建一个 [EdgeInsets] tween。

[begin] 和 [end] 属性可以为 null；null 值会被视为没有内边距的 [EdgeInsets]。

## 实例方法

### lerp

```dart
EdgeInsets lerp(double t)
```

override
返回该变量在给定动画时钟值下的值。
