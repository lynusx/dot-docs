---
title: RestorableRouteFuture
slug: RestorableRouteFuture-class
---

提供对某个 [Route] 对象及其返回值的访问，该路由是通过 navigator 的某个"可恢复"API 方法添加的。

当某个 [State] 对象想要访问它压入 [Navigator] 的 [Route] 对象的返回值时，[RestorableRouteFuture] 能确保它在状态恢复之后仍然可以访问该值。

要在由 [navigatorFinder] 确定的 navigator 上显示新路由，请调用 [present]，它会触发 [onPresent] 回调。[onPresent] 回调必须使用某个"可恢复"API 方法，向传给它的 navigator 添加一个新路由。当新添加的路由完成时，会执行 [onComplete] 回调，该回调会接收到该路由的返回值，该值可能为 null。

只要通过 [present] 添加的路由还显示在 navigator 上，就可以通过 [route] getter 访问它。

如果该属性被恢复到了曾经调用过 [present]、但路由尚未完成的状态，[RestorableRouteFuture] 会再次从 navigator 获取被恢复的路由对象，并在其完成后调用 [onComplete]。

[RestorableRouteFuture] 只能跟踪一个活跃的 [route]。调用 [present] 添加了一个路由之后，只有等之前添加的路由完成后，才能再次调用它。

{@tool dartpad}
此示例在 `_MyHomeState` 中使用 [RestorableRouteFuture] 来压入一个新的 `MyCounter` 路由并获取其返回值。

** See code in examples/api/lib/widgets/navigator/restorable_route_future.0.dart **
{@end-tool}

## 构造函数

### new

```dart
RestorableRouteFuture({
  NavigatorFinderCallback navigatorFinder = _defaultNavigatorFinder,
  required RoutePresentationCallback onPresent,
  RouteCompletionCallback<T>? onComplete,
})
```

创建一个 [RestorableRouteFuture]。

## 实例属性

### isPresent

无 setter
[present] 创建的 [Route] 当前是否处于显示状态。

调用 [present] 后返回 true，直到该 [Route] 完成为止。

### navigatorFinder

一个回调，根据该属性所注册的 [State] 对象的 [BuildContext]，返回 [onPresent] 中实例化的路由所要添加到的那个 navigator 的 [NavigatorState]。

### onComplete

一个回调，在通过 [onPresent] 添加的 [Route] 完成时被调用。

该路由的返回值会被传给此方法。

### onPresent

一个向传入的 navigator 添加新 [Route] 的回调。

该回调必须使用 [NavigatorState] 上名称中带有 "restorable" 的某个 API 方法（例如 [NavigatorState.restorablePush]、[NavigatorState.restorablePushNamed] 等），并返回这些方法所返回的不透明 ID。

调用 [present] 时，会以传给该方法的 `arguments` 对象，以及从 [navigatorFinder] 获取的 [NavigatorState]，来触发此回调。

### route

无 setter
[present] 添加到 Navigator 上的路由。

当前没有路由处于显示状态时返回 null

## 实例方法

### present

```dart
void present([Object? arguments])
```

显示由 [onPresent] 创建的路由，并在其完成时调用 [onComplete]。

`arguments` 对象会被传给 [onPresent]，可用于自定义该路由。它必须能通过 [StandardMessageCodec] 序列化。通常会用 [Map] 来传递键值对。
