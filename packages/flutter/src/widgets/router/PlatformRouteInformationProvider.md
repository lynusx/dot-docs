---
title: PlatformRouteInformationProvider
slug: PlatformRouteInformationProvider-class
---

传播平台路由信息变化的路由信息提供者。

此提供者还会通过消息通道方法 [SystemNavigator.routeInformationUpdated]，把来自 [Router] 组件的新路由信息报告回引擎。

每次调用 [SystemNavigator.routeInformationUpdated] 时，也会调用 [SystemNavigator.selectMultiEntryHistory] 方法。这会覆盖 [Navigator.reportsRouteUpdateToEngine] 的初始化行为。

## 构造函数

### new

```dart
PlatformRouteInformationProvider({
  required RouteInformation initialRouteInformation,
})
```

创建一个平台路由信息提供者。

使用 [initialRouteInformation] 为此提供者设置默认路由信息。
