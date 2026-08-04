---
title: GestureTapUpCallback
slug: GestureTapUpCallback-typedef
---

```dart
typedef GestureTapUpCallback = void Function(TapUpDetails details)
```

{@template flutter.gestures.tap.GestureTapUpCallback}
Signature for when a pointer that will trigger a tap has stopped contacting the screen.

The position at which the pointer stopped contacting the screen is available in the `details`.
{@endtemplate}

See also:

- [GestureDetector.onTapUp], which matches this signature.
- [TapGestureRecognizer], which uses this signature in one of its callbacks.

