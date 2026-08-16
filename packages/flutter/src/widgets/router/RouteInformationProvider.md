---
title: RouteInformationProvider
slug: RouteInformationProvider-class
---

一个为 [Router] 组件提供路由信息的路由信息提供者。

此提供者负责通过 [value] getter 传递路由信息，并在有新的路由信息可用时通知监听器（通常是 [Router] 组件）。

当路由器选择进行路由信息报告时（即重写 [RouterDelegate.currentConfiguration] 使其返回非 null 值），应重写 [routerReportsNewRouteInformation] 方法来处理该路由信息。

另请参阅：

- [PlatformRouteInformationProvider]：它把自身与 [WidgetsBindingObserver.didPushRoute] 相连接，从而将平台的推送路由意图传播给 [Router] 组件，同时也通过重写 [routerReportsNewRouteInformation]，把来自 [Router] 的新路由信息报告回引擎。

## 实例方法

### routerReportsNewRouteInformation

```dart
void routerReportsNewRouteInformation(
  RouteInformation routeInformation, {
  RouteInformationReportingType type = RouteInformationReportingType.none,
})
```

当 [Router] 组件报告新的路由信息时被调用的回调。

子类可以重写此方法来更新自身的值或触发其他副作用。例如，[PlatformRouteInformationProvider] 重写了此方法，用于把路由信息报告回引擎。

`routeInformation` 是由 Router 重建时生成的新路由信息，它可以与 [value] 相同，也可以不同。

`type` 表示 [Router] 报告此 `routeInformation` 时的意图。在决定如何用 `routeInformation` 更新 [RouteInformationProvider] 子类的内部状态时，这个参数会很有用。例如，[PlatformRouteInformationProvider] 就用这个属性来决定是用新的 `routeInformation` 推送（push）还是替换（replace）浏览器历史记录条目。

有关 [Router] 如何判断一次导航事件的更多信息，请参阅 [Router] 文档中的 "URL updates for web applications" 一节。
