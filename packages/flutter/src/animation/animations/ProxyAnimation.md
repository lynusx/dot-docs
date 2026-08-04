---
title: ProxyAnimation
slug: ProxyAnimation-class
---

An animation that is a proxy for another animation.

A proxy animation is useful because the parent animation can be mutated. For example, one object can create a proxy animation, hand the proxy to another object, and then later change the animation from which the proxy receives its value.

## 构造函数

### new

```dart
ProxyAnimation([Animation<double>? animation])
```

Creates a proxy animation.

If the animation argument is omitted, the proxy animation will have the status [AnimationStatus.dismissed] and a value of 0.0.

## 实例属性

### parent
no setter
The animation whose value this animation will proxy.

This value is mutable. When mutated, the listeners on the proxy animation will be transparently updated to be listening to the new parent animation.

