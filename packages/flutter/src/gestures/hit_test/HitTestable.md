---
title: HitTestable
slug: HitTestable-class
---

An object that can hit-test pointers.

## 实例方法

### hitTest

```dart
void hitTest(HitTestResult result, Offset position)
```

Deprecated. Use [hitTestInView] instead.

### hitTestInView

```dart
void hitTestInView(
  HitTestResult result,
  Offset position,
  int viewId,
)
```

Fills the provided [HitTestResult] with [HitTestEntry]s for objects that are hit at the given `position` in the view identified by `viewId`.

