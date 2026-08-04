---
title: VelocityTracker
slug: VelocityTracker-class
---

Computes a pointer's velocity based on data from [PointerMoveEvent]s.

The input data is provided by calling [addPosition]. Adding data is cheap.

To obtain a velocity, call [getVelocity] or [getVelocityEstimate]. This will compute the velocity based on the data added so far. Only call these when you need to use the velocity, as they are comparatively expensive.

The quality of the velocity estimation will be better if more data points have been received.

## 构造函数

### withKind

```dart
VelocityTracker.withKind(PointerDeviceKind kind)
```

Create a new velocity tracker for a pointer [kind].

## 实例属性

### kind
The kind of pointer this tracker is for.

## 实例方法

### addPosition

```dart
void addPosition(Duration time, Offset position)
```

Adds a position as the given time to the tracker.

### getVelocity

```dart
Velocity getVelocity()
```

Computes the velocity of the pointer at the time of the last provided data point.

This can be expensive. Only call this when you need the velocity.

Returns [Velocity.zero] if there is no data from which to compute an estimate or if the estimated velocity is zero.

### getVelocityEstimate

```dart
VelocityEstimate? getVelocityEstimate()
```

Returns an estimate of the velocity of the object being tracked by the tracker given the current information available to the tracker.

Information is added using [addPosition].

Returns null if there is no data on which to base an estimate.

