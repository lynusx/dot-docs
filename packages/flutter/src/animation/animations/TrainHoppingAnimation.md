---
title: TrainHoppingAnimation
slug: TrainHoppingAnimation-class
---

This animation starts by proxying one animation, but when the value of that animation crosses the value of the second (either because the second is going in the opposite direction, or because the one overtakes the other), the animation hops over to proxying the second animation.

When the [TrainHoppingAnimation] starts proxying the second animation instead of the first, the [onSwitchedTrain] callback is called.

If the two animations start at the same value, then the [TrainHoppingAnimation] immediately hops to the second animation, and the [onSwitchedTrain] callback is not called. If only one animation is provided (i.e. if the second is null), then the [TrainHoppingAnimation] just proxies the first animation.

Since this object must track the two animations even when it has no listeners of its own, instead of shutting down when all its listeners are removed, it exposes a [dispose()] method. Call this method to shut this object down.

## 构造函数

### new

```dart
TrainHoppingAnimation(
  Animation<double>? _currentTrain,
  Animation<double>? _nextTrain, {
  VoidCallback? onSwitchedTrain,
})
```

Creates a train-hopping animation.

The current train argument must not be null but the next train argument can be null. If the next train is null, then this object will just proxy the first animation and never hop.

## 实例属性

### currentTrain
no setter
The animation that is currently driving this animation.

The identity of this object will change from the first animation to the second animation when [onSwitchedTrain] is called.

### onSwitchedTrain
Called when this animation switches to be driven by the second animation.

This is not called if the two animations provided to the constructor have the same value at the time of the call to the constructor. In that case, the second animation is used from the start, and the first is ignored.

## 实例方法

### dispose

```dart
void dispose()
```

override
Frees all the resources used by this performance. After this is called, this object is no longer usable.

