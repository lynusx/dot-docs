---
title: RouterDelegate
slug: RouterDelegate-class
---

一个由 [Router] 组件用来构建和配置导航组件的代理。

此代理是 [Router] 组件的核心部分。它响应来自引擎的推送路由和弹出路由意图，并通知 [Router] 重建。当 [Router] 组件构建时，它也充当构建器的角色，构建一个导航组件（通常是 [Navigator]）。

当引擎推送一个新路由时，路由信息会由 [RouteInformationParser] 解析，生成类型为 T 的配置。路由委托通过 [setInitialRoutePath] 或 [setNewRoutePath] 接收该配置来配置自身，并在被要求时（[build]）构建最新的导航组件。

在实现子类时，可以考虑定义一个 [Listenable] 的应用状态对象，用来构建导航组件。当应用状态发生变化、以及当路由委托收到与路由相关的引擎意图时（例如 [setNewRoutePath]、[setInitialRoutePath] 或 [popRoute]），路由委托应相应地更新应用状态，并通知其自身的监听器。

所有子类都必须实现 [setNewRoutePath]、[popRoute] 和 [build]。

## State Restoration（状态恢复）

如果拥有此代理的 [Router] 配置了状态恢复功能，它会通过以下机制持久化并恢复此 [RouterDelegate] 的配置：在应用被操作系统终止之前，[currentConfiguration] 的值会被序列化并持久化保存。应用重启后，该值会被反序列化，并通过调用 [setRestoredRoutePath]（默认情况下只是调用 [setNewRoutePath]）传回给 [RouterDelegate]。使用所提供的配置信息来恢复其内部状态，是 [RouterDelegate] 的职责。

另请参阅：

- [RouteInformationParser]：负责在把路由信息传给路由委托之前，先将其解析成一个配置。
- [Router]：将所有代理连接在一起，提供完整可用路由方案的组件。

## 实例属性

### currentConfiguration

无 setter
当 [Router] 检测到路由信息可能因重建而发生变化时被调用。

如果此 getter 返回非空值，[Router] 将开始把新的路由信息报告回引擎。在 Web 应用中，新的路由信息会被用来填充浏览器历史记录，从而支持前进和后退按钮。

重写此方法时，此 getter 返回的配置必须能够在被传回 [setNewRoutePath] 时，重建出当前的应用状态，并在 [build] 方法中用相同的配置构建组件。否则，浏览器的前进和后退按钮将无法正常工作。

默认情况下，此 getter 返回 null，从而阻止 [Router] 报告路由信息。要启用此功能，子类可以重写此 getter 使其返回当前配置。

最多只能有一个 [Router] 启用路由信息报告功能。通常只应由 [WidgetsApp.router] 创建的最顶层 [Router] 选择启用路由信息报告。

## State Restoration（状态恢复）

[Router] 也使用此 getter 来实现状态恢复。在状态序列化期间，[Router] 会持久化保存当前配置；在状态恢复期间，则通过调用 [setRestoredRoutePath] 把该配置传回给代理。

## 实例方法

### build

```dart
Widget build(BuildContext context)
```

由 [Router] 调用，用于获取表示当前状态的组件树。

每当 [setInitialRoutePath]、[setNewRoutePath] 或 [setRestoredRoutePath] 返回的 [Future] 完成时，以及此对象通知其客户端时（参见此接口所包含的 [Listenable] 接口），都会调用此方法。此外，它也可能在其他时机被调用。因此重要的是：上述这些方法在各自的 future 完成之前，都不应更新 [build] 方法所使用的状态。

通常此方法会返回一个配置得当的 [Navigator]。如果确实打算创建一个导航器，可以考虑使用 [PopNavigatorRouterDelegateMixin]。如果使用此代理的 [Router] 启用了状态恢复功能，可以考虑为此方法返回的 [Navigator] 提供一个非空的 [Navigator.restorationScopeId]。

此方法不能返回 null。

`context` 是该 [Router] 的构建上下文（build context）。

### popRoute

```dart
Future<bool> popRoute()
```

当 [Router.backButtonDispatcher] 报告操作系统正在请求弹出当前路由时，由 [Router] 调用。

此方法应返回一个布尔类型的 [Future]，表示此代理是否处理了该请求。返回 true 表示请求已被处理，并阻止其继续向上冒泡。返回 false 表示此代理未处理该请求，因此在嵌套的 [Router] 设置中，该请求可能会继续传给父级的 [BackButtonDispatcher]。如果请求到达根 [WidgetsBinding] 时仍未被处理，则会请求平台通过调用 [SystemNavigator.pop] 来关闭应用。

如果结果可以同步计算得出，可以考虑使用 [SynchronousFuture]，这样 [Router] 就不需要等待下一个微任务（microtask）来安排构建。

### setInitialRoutePath

```dart
Future<void> setInitialRoutePath(T configuration)
```

在启动时由 [Router] 调用，传入 [RouteInformationParser] 解析初始路由所得到的结构。

此方法应配置 [RouterDelegate]，使得在调用 [build] 时，能够创建出与初始路由相匹配的组件树。

默认情况下，此方法会把 [configuration] 转发给 [setNewRoutePath]。

如果结果可以同步计算得出，可以考虑使用 [SynchronousFuture]，这样 [Router] 就不需要等待下一个微任务（microtask）来安排构建。

另请参阅：

- [setRestoredRoutePath]：在状态恢复期间，会调用此方法而不是本方法。

### setNewRoutePath

```dart
Future<void> setNewRoutePath(T configuration)
```

当 [Router.routeInformationProvider] 报告操作系统已向应用推送了一个新路由时，由 [Router] 调用。

如果结果可以同步计算得出，可以考虑使用 [SynchronousFuture]，这样 [Router] 就不需要等待下一个微任务（microtask）来安排构建。

### setRestoredRoutePath

```dart
Future<void> setRestoredRoutePath(T configuration)
```

在状态恢复期间由 [Router] 调用。

当 [Router] 配置了状态恢复功能时，会在状态序列化期间持久化保存 [currentConfiguration] 的值。在状态恢复期间，[Router] 会调用此方法（而不是 [setInitialRoutePath]）把之前的配置传回给代理。根据所提供的配置恢复其内部状态，是该代理的职责。

默认情况下，此方法会把 `configuration` 转发给 [setNewRoutePath]。
