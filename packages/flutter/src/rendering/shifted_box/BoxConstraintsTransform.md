---
title: BoxConstraintsTransform
slug: BoxConstraintsTransform-typedef
---

```dart
typedef BoxConstraintsTransform =
    BoxConstraints Function(BoxConstraints constraints)
```

Signature for a function that transforms a [BoxConstraints] to another [BoxConstraints].

Used by [RenderConstraintsTransformBox] and [ConstraintsTransformBox]. Typically the caller requires the returned [BoxConstraints] to be [BoxConstraints.isNormalized].

