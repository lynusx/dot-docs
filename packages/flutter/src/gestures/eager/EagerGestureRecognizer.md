---
title: EagerGestureRecognizer
slug: EagerGestureRecognizer-class
---

A gesture recognizer that eagerly claims victory in all gesture arenas.

This is typically passed in [AndroidView.gestureRecognizers] in order to immediately dispatch all touch events inside the view bounds to the embedded Android view. See [AndroidView.gestureRecognizers] for more details.

## 构造函数

### new

```dart
EagerGestureRecognizer({
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
})
```

Create an eager gesture recognizer.

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

