---
title: RouterConfig
slug: RouterConfig-class
---

一个用于配置 [Router] 组件的便捷集合。

要配置一个 [Router] 组件，需要提供多个代理：[RouteInformationProvider]、[RouteInformationParser]、[RouterDelegate] 和 [BackButtonDispatcher]。这个抽象类提供了一种方式，把这些代理打包成单个对象来配置 [Router]。

[backButtonDispatcher]、[routeInformationProvider] 和 [routeInformationProvider] 都是可选的。

[routeInformationProvider] 和 [routeInformationParser] 必须同时提供，或同时不提供。

## 构造函数

### new

```dart
const RouterConfig({
  RouteInformationProvider? routeInformationProvider,
  RouteInformationParser<T>? routeInformationParser,
  required RouterDelegate<T> routerDelegate,
  BackButtonDispatcher? backButtonDispatcher,
})
```

创建一个 [RouterConfig]。

[backButtonDispatcher]、[routeInformationProvider] 和 [routeInformationParser] 都是可选的。

[routeInformationProvider] 和 [routeInformationParser] 必须同时提供，或同时不提供。

## 实例属性

### backButtonDispatcher

用于配置 [Router] 的 [BackButtonDispatcher]。

### routeInformationParser

用于配置 [Router] 的 [RouteInformationParser]。

### routeInformationProvider

用于配置 [Router] 的 [RouteInformationProvider]。

### routerDelegate

用于配置 [Router] 的 [RouterDelegate]。
