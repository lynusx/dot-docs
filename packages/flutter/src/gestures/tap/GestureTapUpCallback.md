---
title: GestureTapUpCallback
slug: GestureTapUpCallback-typedef
---

```dart
typedef GestureTapUpCallback = void Function(TapUpDetails details)
```

{@template flutter.gestures.tap.GestureTapUpCallback}
当即将触发点击的指针停止接触屏幕时的回调签名。

指针停止接触屏幕的位置可在 `details` 中获取。
{@endtemplate}

另请参阅：

- [GestureDetector.onTapUp]，与此签名匹配。
- [TapGestureRecognizer]，在其某个回调中使用此签名。
