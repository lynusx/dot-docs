---
title: SnackBarClosedReason
slug: SnackBarClosedReason-enum
---

指定 [SnackBar] 是如何被关闭的。

[ScaffoldMessengerState.showSnackBar] 函数会返回一个 [ScaffoldFeatureController]。该控制器 closed 属性的值是一个 Future，会解析为 SnackBarClosedReason。需要知道某个 SnackBar 是如何被关闭的应用，可以使用这个值。

示例：

```dart
ScaffoldMessenger.of(context).showSnackBar(
  const SnackBar(
    content: Text('He likes me. I think he likes me.'),
  )
).closed.then((SnackBarClosedReason reason) {
   // ...
});
```

## 枚举值

### action

该 SnackBar 是在用户点按 [SnackBarAction] 后被关闭的。

### dismiss

该 SnackBar 是通过 [SemanticsAction.dismiss] 被关闭的。

### swipe

该 SnackBar 是被用户的滑动手势关闭的。

### hide

该 SnackBar 是通过 [ScaffoldFeatureController] 的 close 回调，或直接调用 [ScaffoldMessengerState.hideCurrentSnackBar] 被关闭的。

### remove

该 SnackBar 是通过调用 [ScaffoldMessengerState.removeCurrentSnackBar] 被关闭的。

### timeout

该 SnackBar 是因为计时器到期而被关闭的。
