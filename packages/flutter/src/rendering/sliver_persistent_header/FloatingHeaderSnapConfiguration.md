---
title: FloatingHeaderSnapConfiguration
slug: FloatingHeaderSnapConfiguration-class
---

Specifies how a floating header is to be "snapped" (animated) into or out of view.

See also:

- [RenderSliverFloatingPersistentHeader.maybeStartSnapAnimation] and [RenderSliverFloatingPersistentHeader.maybeStopSnapAnimation], which start or stop the floating header's animation.
- [SliverAppBar], which creates a header that can be pinned, floating, and snapped into view via the corresponding parameters.

## 构造函数

### new

```dart
FloatingHeaderSnapConfiguration({
  Curve curve = Curves.ease,
  Duration duration = const Duration(milliseconds: 300),
})
```

Creates an object that specifies how a floating header is to be "snapped" (animated) into or out of view.

## 实例属性

### curve
The snap animation curve.

### duration
The snap animation's duration.

