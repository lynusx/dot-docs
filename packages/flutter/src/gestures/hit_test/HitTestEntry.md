---
title: HitTestEntry
slug: HitTestEntry-class
---

Data collected during a hit test about a specific [HitTestTarget].

Subclass this object to pass additional information from the hit test phase to the event propagation phase.

## 构造函数

### new

```dart
HitTestEntry(T target)
```

Creates a hit test entry.

## 实例属性

### target
The [HitTestTarget] encountered during the hit test.

### transform
no setter
Returns a matrix describing how [PointerEvent]s delivered to this [HitTestEntry] should be transformed from the global coordinate space of the screen to the local coordinate space of [target].

See also:

- [BoxHitTestResult.addWithPaintTransform], which is used during hit testing to build up this transform.

