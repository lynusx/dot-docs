---
title: RouteTransitionsBuilder
slug: RouteTransitionsBuilder-typedef
---

```dart
typedef RouteTransitionsBuilder =
    Widget Function(
      BuildContext context,
      Animation<double> animation,
      Animation<double> secondaryAnimation,
      Widget child,
    )
```

用于构建路由过渡效果的函数签名。在 [PageRouteBuilder] 和 [showGeneralDialog] 中使用。

当该路由被压入或弹出 [Navigator] 时,[animation] 参数驱动该路由的过渡效果。[secondaryAnimation] 参数让该路由能够与其上方路由的过渡效果相协调：当一个新路由被压入到该路由之上时,该路由的 [secondaryAnimation] 会从 0.0 运行到 1.0;当该新路由被弹出时,它会从 1.0 运行到 0.0。

只有当该路由的 [TransitionRoute.canTransitionTo] 方法和下一个路由的 [TransitionRoute.canTransitionFrom] 方法都返回 true 时,该路由才会收到正在运行的 [secondaryAnimation]。否则,[secondaryAnimation] 会保持为 [kAlwaysDismissedAnimation]。

有关各参数的完整定义,参见 [ModalRoute.buildTransitions]。
