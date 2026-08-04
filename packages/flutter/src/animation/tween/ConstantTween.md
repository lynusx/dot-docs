---
title: ConstantTween
slug: ConstantTween-class
---

A tween with a constant value.

## 构造函数

### new

```dart
ConstantTween(T value)
```

Create a tween whose [begin] and [end] values equal [value].

## 实例方法

### lerp

```dart
T lerp(double t)
```

override
This tween doesn't interpolate, it always returns the same value.

