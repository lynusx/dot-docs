---
title: NavigatorObserver
slug: NavigatorObserver-class
---

用于观察 [Navigator] 行为的接口。

## 实例属性

### navigator

无 setter
该观察者正在观察的 navigator（如果有的话）。

## 实例方法

### didChangeTop

```dart
void didChangeTop(
  Route<dynamic> topRoute,
  Route<dynamic>? previousTopRoute,
)
```

最顶层的路由发生了变化。

`topRoute` 是新的最顶层路由。它可能是新压入屏幕顶部的路由，也可能是因为之前的最顶层路由被出栈而成为新最顶层路由的既有路由。

`previousTopRoute` 是变化前的最顶层路由。它可能是被移出屏幕的路由，也可能是即将被 `topRoute` 覆盖的路由。如果这是首次构建，该值也可能为 null。

### didPop

```dart
void didPop(Route<dynamic> route, Route<dynamic>? previousRoute)
```

[Navigator] 出栈了 `route`。

紧挨在该路由下方、也就是新激活的路由，是 `previousRoute`。

### didPush

```dart
void didPush(Route<dynamic> route, Route<dynamic>? previousRoute)
```

[Navigator] 压入了 `route`。

紧挨在该路由下方、也就是此前激活的路由，是 `previousRoute`。

### didRemove

```dart
void didRemove(Route<dynamic> route, Route<dynamic>? previousRoute)
```

[Navigator] 移除了 `route`。

如果只移除了一个路由，那么紧挨在该路由下方的路由（如果有的话）就是 `previousRoute`。

如果同时移除了多个路由，那么最底层被移除路由下方的路由（如果有的话）就是 `previousRoute`，并且该方法会针对每个被移除的路由各调用一次，顺序是从最顶层到最底层。

### didReplace

```dart
void didReplace({
  Route<dynamic>? newRoute,
  Route<dynamic>? oldRoute,
})
```

[Navigator] 用 `newRoute` 替换了 `oldRoute`。

### didStartUserGesture

```dart
void didStartUserGesture(
  Route<dynamic> route,
  Route<dynamic>? previousRoute,
)
```

[Navigator] 的路由正在被用户手势移动。

例如，当 iOS 的返回手势开始时会调用此方法，用于在这类交互过程中禁用 hero 动画。

### didStopUserGesture

```dart
void didStopUserGesture()
```

用户手势不再控制 [Navigator]。

与此前调用的 [didStartUserGesture] 成对出现。
