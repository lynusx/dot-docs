---
title: DelegatedTransitionBuilder
slug: DelegatedTransitionBuilder-typedef
---

```dart
typedef DelegatedTransitionBuilder =
    Widget? Function(
      BuildContext context,
      Animation<double> animation,
      Animation<double> secondaryAnimation,
      bool allowSnapshotting,
      Widget? child,
    )
```

用于控制页面退出过渡效果的 builder 签名。

当一个新路由进入路由栈时，`animation` 参数通常用于控制最顶层路由的进入与退出过渡效果。紧邻新路由下方那个路由的退出过渡效果，则由 `secondaryAnimation` 控制；当最顶层路由从路由栈中弹出时，`secondaryAnimation` 同样控制旧路由的过渡效果。

通常作为 [ModalRoute.delegatedTransition] 的参数使用。
