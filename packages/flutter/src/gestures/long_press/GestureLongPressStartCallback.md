---
title: GestureLongPressStartCallback
slug: GestureLongPressStartCallback-typedef
---

```dart
typedef GestureLongPressStartCallback =
    void Function(LongPressStartDetails details)
```

Callback signature for [LongPressGestureRecognizer.onLongPressStart].

Called when a pointer has remained in contact with the screen at the same location for a long period of time. Also reports the long press down position.

See also:

- [GestureDetector.onLongPressStart], which matches this signature.
- [GestureLongPressCallback], which is the same signature without the details.

