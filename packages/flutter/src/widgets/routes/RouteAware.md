---
title: RouteAware
slug: RouteAware-class
---

一个用于感知自身当前 [Route] 的对象所使用的接口。

它与 [RouteObserver] 配合使用,让 widget 能够感知 [Navigator] 会话历史记录的变化。

## 实例方法

### didPop

```dart
void didPop()
```

当前路由被弹出（pop）时调用。

### didPopNext

```dart
void didPopNext()
```

当最顶层路由被弹出、当前路由重新出现时调用。

### didPush

```dart
void didPush()
```

当前路由被压入（push）时调用。

### didPushNext

```dart
void didPushNext()
```

当一个新路由被压入到该路由上方、暂时遮挡了该路由时调用。

该方法在压入操作期间同步调用,在过渡动画完成之前就会触发。当前路由在动画退场过程中可能仍部分可见。如果需要在路由完全被遮挡后再执行操作,可以考虑使用 [ModalRoute.secondaryAnimation] 来监听动画完成,例如：

{@tool snippet}

```dart
ModalRoute.of(context)?.secondaryAnimation?.addStatusListener((AnimationStatus status) {
  if (status == AnimationStatus.completed) {
    // This route is now fully obscured by the new route.
  }
});
```

{@end-tool}
