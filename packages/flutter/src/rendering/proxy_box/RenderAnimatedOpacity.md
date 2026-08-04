---
title: RenderAnimatedOpacity
slug: RenderAnimatedOpacity-class
---

Makes its child partially transparent, driven from an [Animation].

This is a variant of [RenderOpacity] that uses an [Animation<double>] rather than a [double] to control the opacity.

## 构造函数

### new

```dart
RenderAnimatedOpacity({
  required Animation<double> opacity,
  bool alwaysIncludeSemantics = false,
  RenderBox? child,
})
```

Creates a partially transparent render object.

