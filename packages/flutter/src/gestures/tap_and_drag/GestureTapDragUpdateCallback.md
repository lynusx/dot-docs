---
title: GestureTapDragUpdateCallback
slug: GestureTapDragUpdateCallback-typedef
---

```dart
typedef GestureTapDragUpdateCallback =
    void Function(TapDragUpdateDetails details)
```

{@macro flutter.gestures.dragdetails.GestureDragUpdateCallback}

指针接触屏幕那一刻的连续点击次数由 [TapDragUpdateDetails.consecutiveTapCount] 给出。

由 [BaseTapAndDragGestureRecognizer.onDragUpdate] 使用。
