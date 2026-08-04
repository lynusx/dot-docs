---
title: RouterConfig
slug: RouterConfig-class
---

A convenient bundle to configure a [Router] widget.

To configure a [Router] widget, one needs to provide several delegates, [RouteInformationProvider], [RouteInformationParser], [RouterDelegate], and [BackButtonDispatcher]. This abstract class provides way to bundle these delegates into a single object to configure a [Router].

The [backButtonDispatcher], [routeInformationProvider], and [routeInformationProvider] are optional.

The [routeInformationProvider] and [routeInformationParser] must both be provided or both not provided.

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

Creates a [RouterConfig].

The [backButtonDispatcher], [routeInformationProvider], and [routeInformationParser] are optional.

The [routeInformationProvider] and [routeInformationParser] must both be provided or both not provided.

## 实例属性

### backButtonDispatcher
The [BackButtonDispatcher] that is used to configure the [Router].

### routeInformationParser
The [RouteInformationParser] that is used to configure the [Router].

### routeInformationProvider
The [RouteInformationProvider] that is used to configure the [Router].

### routerDelegate
The [RouterDelegate] that is used to configure the [Router].

