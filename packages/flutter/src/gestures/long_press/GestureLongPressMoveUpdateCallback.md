---
title: GestureLongPressMoveUpdateCallback
slug: GestureLongPressMoveUpdateCallback-typedef
---

```dart
typedef GestureLongPressMoveUpdateCallback =
    void Function(LongPressMoveUpdateDetails details)
```

Callback signature for [LongPressGestureRecognizer.onLongPressMoveUpdate].

Called when a pointer is moving after being held in contact at the same location for a long period of time. Reports the new position and its offset from the original down position.

See also:

- [GestureDetector.onLongPressMoveUpdate], which matches this signature.

