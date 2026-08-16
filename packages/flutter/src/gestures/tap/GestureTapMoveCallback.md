---
title: GestureTapMoveCallback
slug: GestureTapMoveCallback-typedef
---

```dart
typedef GestureTapMoveCallback = void Function(TapMoveDetails details)
```

当触发了点击的指针发生移动时的回调签名。

指针移动到的位置可在 `details` 中获取。

另请参阅：

- [GestureDetector.onTapMove]，与此签名匹配。
- [TapGestureRecognizer]，在其某个回调中使用此签名。
