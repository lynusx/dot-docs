---
title: VelocityTracker
slug: VelocityTracker-class
---

根据 [PointerMoveEvent] 提供的数据，计算指针的速度。

输入数据通过调用 [addPosition] 提供。添加数据的开销很低。

要获取速度，调用 [getVelocity] 或 [getVelocityEstimate]，它们会基于目前为止添加的数据计算速度。只在需要使用速度值时才调用这两个方法，因为它们的开销相对较高。

接收到的数据点越多，速度估算的质量就越好。

## 构造函数

### withKind

```dart
VelocityTracker.withKind(PointerDeviceKind kind)
```

为指定的指针 [kind] 创建一个新的速度跟踪器。

## 实例属性

### kind

此跟踪器所对应的指针类型。

## 实例方法

### addPosition

```dart
void addPosition(Duration time, Offset position)
```

将给定时间对应的一个位置添加到跟踪器中。

### getVelocity

```dart
Velocity getVelocity()
```

计算指针在最后一次提供的数据点对应时刻的速度。

此操作的开销可能较高，只在需要速度值时才调用。

如果没有可用于计算估计值的数据，或估算出的速度为零，则返回 [Velocity.zero]。

### getVelocityEstimate

```dart
VelocityEstimate? getVelocityEstimate()
```

根据跟踪器当前可用的信息，返回对被跟踪对象速度的估计值。

信息通过 [addPosition] 添加。

如果没有可作为估计依据的数据，则返回 null。
