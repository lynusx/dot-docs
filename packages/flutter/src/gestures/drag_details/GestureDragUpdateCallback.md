---
title: GestureDragUpdateCallback
slug: GestureDragUpdateCallback-typedef
---

```dart
typedef GestureDragUpdateCallback = void Function(DragUpdateDetails details)
```

{@template flutter.gestures.dragdetails.GestureDragUpdateCallback}
用于与屏幕保持接触且正在移动的指针再次发生移动时的回调签名。

`details` 对象提供该次触摸的位置，以及自上一次更新以来所移动的距离。
{@endtemplate}

参阅 [DragGestureRecognizer.onUpdate]。
