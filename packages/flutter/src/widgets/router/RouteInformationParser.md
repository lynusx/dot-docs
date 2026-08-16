---
title: RouteInformationParser
slug: RouteInformationParser-class
---

一个代理，供 [Router] 组件用来把路由信息解析成类型 T 的配置。

当 [Router] 组件首次以来自 [Router.routeInformationProvider] 的初始路由信息构建时，以及此后任何由其发出的新路由通知，都会使用此代理。[Router] 组件会用来自 [Router.routeInformationProvider] 的路由信息调用 [parseRouteInformation]。

必须实现 [parseRouteInformation] 或 [parseRouteInformationWithDependencies] 中的一个，否则会抛出运行时错误。

## 构造函数

### new

```dart
const RouteInformationParser()
```

抽象 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 实例方法

### parseRouteInformation

```dart
Future<T> parseRouteInformation(RouteInformation routeInformation)
```

{@template flutter.widgets.RouteInformationParser.parseRouteInformation}
将给定的路由信息转换为解析后的数据，传给 [RouterDelegate]。

此方法应返回一个在解析完成时完成的 future。如果解析器需要与 OEM 线程通信以获取关于该路由的额外数据等情况，解析过程可以是异步的。

如果结果可以同步计算得出，可以考虑使用 [SynchronousFuture]，这样 [Router] 就不需要等待下一个微任务（microtask）才能把数据传给 [RouterDelegate]。
{@endtemplate}

如果解析依赖于来自 [BuildContext] 的其他依赖项，可以改为实现 [parseRouteInformationWithDependencies]。

### parseRouteInformationWithDependencies

```dart
Future<T> parseRouteInformationWithDependencies(
  RouteInformation routeInformation,
  BuildContext context,
)
```

{@macro flutter.widgets.RouteInformationParser.parseRouteInformation}

传入的 [BuildContext] 可用来查找 [InheritedWidget]。如果使用 [BuildContext.dependOnInheritedWidgetOfExactType]，就会创建一个依赖关系；如果该依赖通知其监听器，[Router] 就会重新解析来自其 [RouteInformationProvider] 的 [RouteInformation]。

也可以使用 [BuildContext.getElementForInheritedWidgetOfExactType] 来查找 [InheritedWidget]，而不创建依赖关系。

### restoreRouteInformation

```dart
RouteInformation? restoreRouteInformation(T configuration)
```

根据给定的配置恢复路由信息。

此方法可能返回 null，此时浏览器历史记录不会被更新，状态恢复功能也会被禁用。详见 [Router] 的文档。

当把此方法的返回值传给 [parseRouteInformation] 方法时，后者必须能生成一个等价的配置。
