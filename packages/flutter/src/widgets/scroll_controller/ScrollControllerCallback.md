---
title: ScrollControllerCallback
slug: ScrollControllerCallback-typedef
---

```dart
typedef ScrollControllerCallback = void Function(ScrollPosition position)
```

[ScrollController] 添加或移除某个 [ScrollPosition] 时触发的回调签名。

由于 [ScrollPosition] 要等到 [Scrollable] 构建完成后才会被创建并附加到控制器上，因此可以用这个回调来响应位置被附加到控制器这一事件。

通过直接访问该位置，可以为滚动位置的某些方面附加额外的监听器，例如 [ScrollPosition.isScrollingNotifier]。

由 [ScrollController.onAttach] 和 [ScrollController.onDetach] 使用。
