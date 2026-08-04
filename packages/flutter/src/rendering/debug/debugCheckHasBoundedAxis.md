---
title: debugCheckHasBoundedAxis
slug: debugCheckHasBoundedAxis-function
---

```dart
bool debugCheckHasBoundedAxis(Axis axis, BoxConstraints constraints)
```

Returns true if the given [Axis] is bounded within the given [BoxConstraints] in both the main and cross axis, throwing an exception otherwise.

This is used by viewports during `performLayout` and `computeDryLayout` because bounded constraints are required in order to layout their children.

