---
title: RouteObserver
slug: RouteObserver-class
---

一个 [Navigator] 观察者（observer）,它会在订阅者所对应 [Route] 的状态发生变化时通知这些 [RouteAware]。

每当类型为 `R` 的路由被压入到订阅者自身同类型 `R` 的路由之上,或从中弹出时,[RouteObserver] 都会通知订阅者。例如,这在跟踪页面过渡时很有用,比如 `RouteObserver<PageRoute>` 会在用户从当前页面路由导航到另一个页面路由时,通知所有订阅的 [RouteAware]。

如果想感知任意类型路由的变化,可以考虑实例化一个 `RouteObserver<Route>`。

## 类型参数

在使用更严格的 [lint 规则](https://dart.dev/lints)（尤其是 `always_specify_types` 之类的规则）时,Dart 分析器会要求某些类型必须带上其类型参数。由于 [Route] 类及其子类都有一个类型参数,这也包括传给该类的参数。考虑使用 `dynamic` 来表示整个路由类别,而不只是特定的子类型。例如,要观察所有 [ModalRoute] 变体,可以使用 `RouteObserver<ModalRoute<dynamic>>` 类型。

{@tool dartpad}
该示例演示了如何实现一个 [RouteObserver],以便在 [RouteAware] widget 所对应 [Route] 的状态发生变化时通知它。

** See code in examples/api/lib/widgets/routes/route_observer.0.dart **
{@end-tool}

另请参阅：

- [RouteAware],它与 [RouteObserver] 配合使用,让 widget 能够感知 [Navigator] 会话历史记录的变化。

## 实例方法

### debugObservingRoute

```dart
bool debugObservingRoute(R route)
```

该观察者是否正在管理指定路由的变化。

如果断言（assert）被禁用,该方法会抛出异常。

### subscribe

```dart
void subscribe(RouteAware routeAware, R route)
```

订阅 [routeAware],以便获知 [route] 的变化通知。

此后,[routeAware] 会收到关于 [route] 相关变化的通知,例如当 [route] 被另一个路由遮挡,或 [route] 从 [Navigator] 堆栈中被弹出时。

### unsubscribe

```dart
void unsubscribe(RouteAware routeAware)
```

取消订阅 [routeAware]。

[routeAware] 不再收到其对应路由变化的通知。如果给定的参数订阅了多种类型,该方法会将其从每种类型中取消注册（各取消一次）。
