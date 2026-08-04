---
title: RenderSliverSemanticsAnnotations
slug: RenderSliverSemanticsAnnotations-class
---

Add annotations to the [SemanticsNode] for this subtree.

## 构造函数

### new

```dart
RenderSliverSemanticsAnnotations({
  RenderSliver? child,
  required SemanticsProperties properties,
  bool container = false,
  bool explicitChildNodes = false,
  bool excludeSemantics = false,
  bool blockUserActions = false,
  Locale? localeForSubtree,
  TextDirection? textDirection,
})
```

Creates a render object that attaches a semantic annotation.

If the [SemanticsProperties.attributedLabel] is not null, the [textDirection] must also not be null.

