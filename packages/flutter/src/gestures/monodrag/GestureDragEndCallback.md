---
title: GestureDragEndCallback
slug: GestureDragEndCallback-typedef
---

```dart
typedef GestureDragEndCallback = void Function(DragEndDetails details)
```

{@template flutter.gestures.monodrag.GestureDragEndCallback}
当先前接触屏幕并处于移动状态的指针不再接触屏幕时的回调签名。
指针停止接触屏幕时的移动速度可在 `details` 中获取。
{@endtemplate}

由 [DragGestureRecognizer.onEnd] 使用。
