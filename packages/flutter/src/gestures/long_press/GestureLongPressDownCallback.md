---
title: GestureLongPressDownCallback
slug: GestureLongPressDownCallback-typedef
---

```dart
typedef GestureLongPressDownCallback =
    void Function(LongPressDownDetails details)
```

Callback signature for [LongPressGestureRecognizer.onLongPressDown].

Called when a pointer that might cause a long-press has contacted the screen. The position at which the pointer contacted the screen is available in the `details`.

See also:

- [GestureDetector.onLongPressDown], which matches this signature.
- [GestureLongPressStartCallback], the signature that gets called when the pointer has been in contact with the screen long enough to be considered a long-press.

