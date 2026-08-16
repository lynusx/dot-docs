---
title: NavigatorState
slug: NavigatorState-class
---

[Navigator] 组件的 state。

可以通过调用 [Navigator.of] 获取此类的引用。

## 实例属性

### focusNode

包裹这些路由的 [Focus] 所对应的 [FocusNode]。

### overlay

无 setter
此 navigator 用于其视觉呈现的 overlay。

### userGestureInProgress

无 setter
某个路由当前是否正被用户操控，例如在 iOS 返回手势期间。

另请参阅：

- [userGestureInProgressNotifier]，当 [userGestureInProgress] 的值发生变化时，它会通知其监听者。

### userGestureInProgressNotifier

当 [userGestureInProgress] 的值发生变化时，通知其监听者。

## 实例方法

### canPop

```dart
bool canPop()
```

该 navigator 是否可以出栈。

{@macro flutter.widgets.navigator.canPop}

另请参阅：

- [Route.isFirst]，对于那些 [canPop] 返回 false 的路由，它会返回 true。

### didStartUserGesture

```dart
void didStartUserGesture()
```

该 navigator 正被用户手势控制。

例如，当用户开始一个 iOS 返回手势时会调用此方法。

手势结束时，调用 [didStopUserGesture]。

### didStopUserGesture

```dart
void didStopUserGesture()
```

用户手势已完成。

通知该 navigator：此前通过 [didStartUserGesture] 通知过它的那次手势已经完成。

### finalizeRoute

```dart
void finalizeRoute(Route<dynamic> route)
```

为已从 navigator 出栈的路由完成其生命周期。

当 navigator 出栈某个路由时，navigator 会保留对该路由的引用，以便在 navigator 自身从组件树中移除时能够调用 [Route.dispose]。当路由完成任何退出动画后，该路由应该调用此函数来完成自己的生命周期（例如，以便接收对 [Route.dispose] 的调用）。

给定的 `route` 必须已经接收过一次对 [Route.didPop] 的调用。如果 [Route.didPop] 将要返回 true，此函数可以直接从 [Route.didPop] 内部调用。

### maybePop

```dart
Future<bool> maybePop([T? result])
```

查询当前路由的 [Route.popDisposition] 方法，并据此采取相应行动，其结果可能会出栈该路由；返回该出栈请求是否应被视为已处理。

{@macro flutter.widgets.navigator.maybePop}

另请参阅：

- [Form]，它提供了一个 [Form.canPop] 布尔值，使表单能够阻止由应用返回按钮触发的任何 [pop] 操作。
- [ModalRoute]，它提供了一个 `scopedOnPopCallback`，可用于定义该路由的 `willPop` 方法。

### pop

```dart
void pop([T? result])
```

将最顶层的路由从 navigator 出栈。

{@macro flutter.widgets.navigator.pop}

{@tool snippet}

关闭一个路由的典型用法如下：

```dart
void _handleClose() {
  navigator.pop();
}
```

{@end-tool}
{@tool snippet}

对话框可能会带着一个结果被关闭：

```dart
void _handleAccept() {
  navigator.pop(true); // dialog returns true
}
```

{@end-tool}

### popAndPushNamed

```dart
Future<T?> popAndPushNamed(
  String routeName, {
  TO? result,
  Object? arguments,
})
```

将当前路由从 navigator 出栈，并压入一个具名路由取而代之。

{@macro flutter.widgets.navigator.popAndPushNamed}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@macro flutter.widgets.Navigator.pushNamed}

{@tool snippet}

典型用法如下：

```dart
void _begin() {
  navigator.popAndPushNamed('/nyc/1776');
}
```

{@end-tool}

另请参阅：

- [restorablePopAndPushNamed]，它压入一个可以在状态恢复期间被恢复的新路由。

### popUntil

```dart
void popUntil(RoutePredicate predicate)
```

反复调用 [pop]，直到该谓词返回 true 为止。

{@macro flutter.widgets.navigator.popUntil}

{@tool snippet}

典型用法如下：

```dart
void _doLogout() {
  navigator.popUntil(ModalRoute.withName('/login'));
}
```

{@end-tool}

### popUntilWithResult

```dart
void popUntilWithResult(RoutePredicate predicate, T? result)
```

反复调用 [pop]，直到该谓词返回 true 为止，并将 [result] 返回给最后一个被出栈的路由。

{@macro flutter.widgets.navigator.popUntil}

### push

```dart
Future<T?> push(Route<T> route)
```

将给定的路由压入 navigator。

{@macro flutter.widgets.navigator.push}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@tool snippet}

典型用法如下：

```dart
void _openPage() {
  navigator.push<void>(
    MaterialPageRoute<void>(
      builder: (BuildContext context) => const MyPage(),
    ),
  );
}
```

{@end-tool}

另请参阅：

- [restorablePush]，它压入一个可以在状态恢复期间被恢复的路由。

### pushAndRemoveUntil

```dart
Future<T?> pushAndRemoveUntil(
  Route<T> newRoute,
  RoutePredicate predicate,
)
```

将给定的路由压入 navigator，然后移除之前的所有路由，直到 `predicate` 返回 true 为止。

{@macro flutter.widgets.navigator.pushAndRemoveUntil}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@tool snippet}

典型用法如下：

```dart
void _resetAndOpenPage() {
  navigator.pushAndRemoveUntil<void>(
    MaterialPageRoute<void>(builder: (BuildContext context) => const MyHomePage()),
    ModalRoute.withName('/'),
  );
}
```

{@end-tool}

另请参阅：

- [restorablePushAndRemoveUntil]，它压入一个可以在状态恢复期间被恢复的路由。

### pushNamed

```dart
Future<T?> pushNamed(String routeName, {Object? arguments})
```

将一个具名路由压入 navigator。

{@macro flutter.widgets.navigator.pushNamed}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@macro flutter.widgets.Navigator.pushNamed}

{@tool snippet}

典型用法如下：

```dart
void _aaronBurrSir() {
  navigator.pushNamed('/nyc/1776');
}
```

{@end-tool}

另请参阅：

- [restorablePushNamed]，它压入一个可以在状态恢复期间被恢复的路由。

### pushNamedAndRemoveUntil

```dart
Future<T?> pushNamedAndRemoveUntil(
  String newRouteName,
  RoutePredicate predicate, {
  Object? arguments,
})
```

将具有给定名称的路由压入 navigator，然后移除之前的所有路由，直到 `predicate` 返回 true 为止。

{@macro flutter.widgets.navigator.pushNamedAndRemoveUntil}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@macro flutter.widgets.Navigator.pushNamed}

{@tool snippet}

典型用法如下：

```dart
void _handleOpenCalendar() {
  navigator.pushNamedAndRemoveUntil('/calendar', ModalRoute.withName('/'));
}
```

{@end-tool}

另请参阅：

- [restorablePushNamedAndRemoveUntil]，它压入一个可以在状态恢复期间被恢复的新路由。

### pushReplacement

```dart
Future<T?> pushReplacement(Route<T> newRoute, {TO? result})
```

通过压入给定的路由来替换 navigator 的当前路由，并在新路由完成入场动画后销毁之前的路由。

{@macro flutter.widgets.navigator.pushReplacement}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@tool snippet}

典型用法如下：

```dart
void _doOpenPage() {
  navigator.pushReplacement<void, void>(
    MaterialPageRoute<void>(
      builder: (BuildContext context) => const MyHomePage(),
    ),
  );
}
```

{@end-tool}

另请参阅：

- [restorablePushReplacement]，它压入一个可以在状态恢复期间被恢复的替换路由。

### pushReplacementNamed

```dart
Future<T?> pushReplacementNamed(
  String routeName, {
  TO? result,
  Object? arguments,
})
```

通过压入名为 [routeName] 的路由来替换 navigator 的当前路由，并在新路由完成入场动画后销毁之前的路由。

{@macro flutter.widgets.navigator.pushReplacementNamed}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@macro flutter.widgets.Navigator.pushNamed}

{@tool snippet}

典型用法如下：

```dart
void _startBike() {
  navigator.pushReplacementNamed('/jouett/1781');
}
```

{@end-tool}

另请参阅：

- [restorablePushReplacementNamed]，它压入一个可以在状态恢复期间被恢复的替换路由。

### removeRoute

```dart
void removeRoute(Route<T> route, [T? result])
```

立即将 `route` 从 navigator 中移除，并对其调用 [Route.dispose]。

{@macro flutter.widgets.navigator.removeRoute}

### removeRouteBelow

```dart
void removeRouteBelow(Route<T> anchorRoute, [T? result])
```

立即从 navigator 中移除一个路由，并对其调用 [Route.dispose]。要移除的路由是给定 `anchorRoute` 下方的那个路由。

{@macro flutter.widgets.navigator.removeRouteBelow}

### replace

```dart
void replace({
  required Route<dynamic> oldRoute,
  required Route<T> newRoute,
})
```

用一个新路由替换 navigator 上的某个路由。

{@macro flutter.widgets.navigator.replace}

另请参阅：

- [replaceRouteBelow]，作用相同，但通过引用要移除路由上方的那个路由来确定要移除的路由，而不是直接指定。
- [restorableReplace]，它添加一个可以在状态恢复期间被恢复的替换路由。

### replaceRouteBelow

```dart
void replaceRouteBelow({
  required Route<dynamic> anchorRoute,
  required Route<T> newRoute,
})
```

用一个新路由替换 navigator 上的某个路由。要被替换的路由是给定 `anchorRoute` 下方的那个路由。

{@macro flutter.widgets.navigator.replaceRouteBelow}

另请参阅：

- [replace]，作用相同，但直接指定要移除的路由。
- [restorableReplaceRouteBelow]，它添加一个可以在状态恢复期间被恢复的替换路由。

### restorablePopAndPushNamed

```dart
String restorablePopAndPushNamed(
  String routeName, {
  TO? result,
  Object? arguments,
})
```

将当前路由从 navigator 出栈，并压入一个具名路由取而代之。

{@macro flutter.widgets.navigator.restorablePopAndPushNamed}

{@macro flutter.widgets.navigator.popAndPushNamed}

{@macro flutter.widgets.Navigator.restorablePushNamed.arguments}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool snippet}

典型用法如下：

```dart
void _end() {
  navigator.restorablePopAndPushNamed('/nyc/1776');
}
```

{@end-tool}

### restorablePush

```dart
String restorablePush(
  RestorableRouteBuilder<T> routeBuilder, {
  Object? arguments,
})
```

将一个新路由压入 navigator。

{@macro flutter.widgets.navigator.restorablePush}

{@macro flutter.widgets.navigator.push}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool dartpad}
典型用法如下：

** See code in examples/api/lib/widgets/navigator/navigator_state.restorable_push.0.dart **
{@end-tool}

### restorablePushAndRemoveUntil

```dart
String restorablePushAndRemoveUntil(
  RestorableRouteBuilder<T> newRouteBuilder,
  RoutePredicate predicate, {
  Object? arguments,
})
```

将一个新路由压入 navigator，然后移除之前的所有路由，直到 `predicate` 返回 true 为止。

{@macro flutter.widgets.navigator.restorablePushAndRemoveUntil}

{@macro flutter.widgets.navigator.pushAndRemoveUntil}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool dartpad}
典型用法如下：

** See code in examples/api/lib/widgets/navigator/navigator_state.restorable_push_and_remove_until.0.dart **
{@end-tool}

### restorablePushNamed

```dart
String restorablePushNamed(String routeName, {Object? arguments})
```

将一个具名路由压入 navigator。

{@macro flutter.widgets.navigator.restorablePushNamed}

{@macro flutter.widgets.navigator.pushNamed}

{@macro flutter.widgets.Navigator.restorablePushNamed.arguments}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool snippet}

典型用法如下：

```dart
void _openDetails() {
  navigator.restorablePushNamed('/nyc/1776');
}
```

{@end-tool}

### restorablePushNamedAndRemoveUntil

```dart
String restorablePushNamedAndRemoveUntil(
  String newRouteName,
  RoutePredicate predicate, {
  Object? arguments,
})
```

将具有给定名称的路由压入 navigator，然后移除之前的所有路由，直到 `predicate` 返回 true 为止。

{@macro flutter.widgets.navigator.restorablePushNamedAndRemoveUntil}

{@macro flutter.widgets.navigator.pushNamedAndRemoveUntil}

{@macro flutter.widgets.Navigator.restorablePushNamed.arguments}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool snippet}

典型用法如下：

```dart
void _openCalendar() {
  navigator.restorablePushNamedAndRemoveUntil('/calendar', ModalRoute.withName('/'));
}
```

{@end-tool}

### restorablePushReplacement

```dart
String restorablePushReplacement(
  RestorableRouteBuilder<T> routeBuilder, {
  TO? result,
  Object? arguments,
})
```

通过压入一个新路由来替换 navigator 的当前路由，并在新路由完成入场动画后销毁之前的路由。

{@macro flutter.widgets.navigator.restorablePushReplacement}

{@macro flutter.widgets.navigator.pushReplacement}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool dartpad}
典型用法如下：

** See code in examples/api/lib/widgets/navigator/navigator_state.restorable_push_replacement.0.dart **
{@end-tool}

### restorablePushReplacementNamed

```dart
String restorablePushReplacementNamed(
  String routeName, {
  TO? result,
  Object? arguments,
})
```

通过压入名为 [routeName] 的路由来替换 navigator 的当前路由，并在新路由完成入场动画后销毁之前的路由。

{@macro flutter.widgets.navigator.restorablePushReplacementNamed}

{@macro flutter.widgets.navigator.pushReplacementNamed}

{@macro flutter.widgets.Navigator.restorablePushNamed.arguments}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool snippet}

典型用法如下：

```dart
void _startCar() {
  navigator.restorablePushReplacementNamed('/jouett/1781');
}
```

{@end-tool}

### restorableReplace

```dart
String restorableReplace({
  required Route<dynamic> oldRoute,
  required RestorableRouteBuilder<T> newRouteBuilder,
  Object? arguments,
})
```

用一个新路由替换 navigator 上的某个路由。

{@macro flutter.widgets.navigator.restorableReplace}

{@macro flutter.widgets.navigator.replace}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

### restorableReplaceRouteBelow

```dart
String restorableReplaceRouteBelow({
  required Route<dynamic> anchorRoute,
  required RestorableRouteBuilder<T> newRouteBuilder,
  Object? arguments,
})
```

用一个新路由替换 navigator 上的某个路由。要被替换的路由是给定 `anchorRoute` 下方的那个路由。

{@macro flutter.widgets.navigator.restorableReplaceRouteBelow}

{@macro flutter.widgets.navigator.replaceRouteBelow}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}
