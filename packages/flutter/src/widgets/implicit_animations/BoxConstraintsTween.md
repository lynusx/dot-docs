---
title: BoxConstraintsTween
slug: BoxConstraintsTween-class
---

两个 [BoxConstraints] 之间的插值。

这个类将 [Tween<BoxConstraints>] 的插值特化为使用 [BoxConstraints.lerp]。

关于如何使用插值对象的讨论见 [Tween]。

## 构造函数

### new

```dart
BoxConstraintsTween({T? begin, T? end})
```

创建一个 [BoxConstraints] tween。

[begin] 和 [end] 属性可以为 null；null 值会被视为大小为零的紧约束。

## 实例方法

### lerp

```dart
BoxConstraints lerp(double t)
```

override
返回该变量在给定动画时钟值下的值。
