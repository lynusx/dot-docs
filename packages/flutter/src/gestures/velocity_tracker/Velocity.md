---
title: Velocity
slug: Velocity-class
---

二维空间中的一个速度。

## 构造函数

### new

```dart
const Velocity({required Offset pixelsPerSecond})
```

创建一个 [Velocity]。

## 静态属性

### zero

一个完全静止、没有任何移动的速度。

## 实例属性

### pixelsPerSecond

x 方向和 y 方向上速度的每秒像素数。

## 实例方法

### clampMagnitude

```dart
Velocity clampMagnitude(double minValue, double maxValue)
```

返回一个大小被限制在 [minValue] 和 [maxValue] 之间的速度。

如果此 Velocity 的大小小于 minValue，则返回一个方向相同、大小为 [minValue] 的新 Velocity。类似地，如果此 Velocity 的大小大于 maxValue，则返回一个方向相同、大小为 [maxValue] 的新 Velocity。

如果此 Velocity 的大小本就在指定范围之内，则直接返回自身。

## 操作符

### +

```dart
Velocity operator +(Velocity other)
```

返回两个速度之和。

### -

```dart
Velocity operator -()
```

返回一个速度的负值。

### -

```dart
Velocity operator -(Velocity other)
```

返回两个速度之差。
