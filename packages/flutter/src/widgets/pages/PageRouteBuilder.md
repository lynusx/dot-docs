---
title: PageRouteBuilder
slug: PageRouteBuilder-class
---

一个用于通过回调来定义一次性页面路由的工具类。

调用者必须定义 [pageBuilder] 函数，用于创建该路由的主要内容。要添加过渡效果，需定义 [transitionsBuilder] 函数。

泛型类型参数 `T` 对应于所创建的 [Route] 对象的类型参数。

另请参阅：

- [Route]，其中记录了泛型类型参数 `T` 的含义。

## 构造函数

### new

```dart
PageRouteBuilder({
  RouteSettings? settings,
  bool? requestFocus,
  required RoutePageBuilder pageBuilder,
  RouteTransitionsBuilder transitionsBuilder = _defaultTransitionsBuilder,
  Duration transitionDuration = const Duration(milliseconds: 300),
  Duration reverseTransitionDuration = const Duration(milliseconds: 300),
  bool opaque = true,
  bool barrierDismissible = false,
  Color? barrierColor,
  String? barrierLabel,
  bool maintainState = true,
  bool fullscreenDialog,
  bool allowSnapshotting = true,
})
```

创建一个委托给构建器回调的路由。

## 实例属性

### pageBuilder

{@template flutter.widgets.pageRouteBuilder.pageBuilder}
用于构建该路由的主要内容。

关于各参数的完整定义，参见 [ModalRoute.buildPage]。
{@endtemplate}

### transitionsBuilder

{@template flutter.widgets.pageRouteBuilder.transitionsBuilder}
用于构建该路由的过渡效果。

[animation] 参数驱动该路由自身的进入和退出过渡。当另一个路由被压入到该路由之上或从其上方弹出时，如果两个路由都允许过渡协调，[secondaryAnimation] 参数会驱动该路由的过渡效果。参见 [TransitionRoute.canTransitionTo] 和 [TransitionRoute.canTransitionFrom]。

关于各参数的完整定义，参见 [ModalRoute.buildTransitions]。
{@endtemplate}

默认的过渡效果是直接切换（jump cut），即没有动画。
