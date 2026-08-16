---
title: GestureLongPressDownCallback
slug: GestureLongPressDownCallback-typedef
---

```dart
typedef GestureLongPressDownCallback =
    void Function(LongPressDownDetails details)
```

[LongPressGestureRecognizer.onLongPressDown] 的回调签名。

当可能引发长按的指针接触屏幕时调用。指针接触屏幕的位置可在 `details` 中获取。

另请参阅：

- [GestureDetector.onLongPressDown]，与此签名一致。
- [GestureLongPressStartCallback]，当指针与屏幕接触足够长时间、被判定为长按时调用的签名。
