---
title: ConstantTween
slug: ConstantTween-class
---

一个具有恒定值的补间动画（Tween）。

## 构造函数

### new

```dart
ConstantTween(T value)
```

创建一个补间动画，其 [begin] 和 [end] 值都等于 [value]。

## 实例方法

### lerp

```dart
T lerp(double t)
```

重写
此补间动画不进行插值，它总是返回相同的值。
