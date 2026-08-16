---
title: EagerGestureRecognizer
slug: EagerGestureRecognizer-class
---

一个手势识别器，在所有手势竞技场中都会主动宣告胜出。

通常将其传入 [AndroidView.gestureRecognizers]，以便将视图边界内的所有触摸事件立即分发给嵌入的 Android 视图。更多详情请参阅 [AndroidView.gestureRecognizers]。

## 构造函数

### new

```dart
EagerGestureRecognizer({
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
})
```

创建一个 EagerGestureRecognizer。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}
