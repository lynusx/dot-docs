---
title: RenderSliverAnimatedOpacity
slug: RenderSliverAnimatedOpacity-class
---

Makes its sliver child partially transparent, driven from an [Animation].

This is a variant of [RenderSliverOpacity] that uses an [Animation<double>] rather than a [double] to control the opacity.

## 构造函数

### new

```dart
RenderSliverAnimatedOpacity({
  required Animation<double> opacity,
  bool alwaysIncludeSemantics = false,
  RenderSliver? sliver,
})
```

Creates a partially transparent render object.

