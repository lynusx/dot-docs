---
title: GestureTapDownCallback
slug: GestureTapDownCallback-typedef
---

```dart
typedef GestureTapDownCallback = void Function(TapDownDetails details)
```

{@template flutter.gestures.tap.GestureTapDownCallback}
当一个可能会引发点击的指针接触屏幕时的回调签名。

指针接触屏幕的位置可在 `details` 中获取。
{@endtemplate}

另请参阅：

- [GestureDetector.onTapDown]，与此签名匹配。
- [TapGestureRecognizer]，在其某个回调中使用此签名。
