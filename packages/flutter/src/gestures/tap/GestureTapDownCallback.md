---
title: GestureTapDownCallback
slug: GestureTapDownCallback-typedef
---

```dart
typedef GestureTapDownCallback = void Function(TapDownDetails details)
```

{@template flutter.gestures.tap.GestureTapDownCallback}
Signature for when a pointer that might cause a tap has contacted the screen.

The position at which the pointer contacted the screen is available in the `details`.
{@endtemplate}

See also:

- [GestureDetector.onTapDown], which matches this signature.
- [TapGestureRecognizer], which uses this signature in one of its callbacks.

