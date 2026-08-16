---
title: PopNavigatorRouterDelegateMixin
slug: PopNavigatorRouterDelegateMixin-mixin
---

一个将 [RouterDelegate.popRoute] 与其构建的 [Navigator] 相连接的 mixin。

当此 mixin 通过 [RouterDelegate.popRoute] 收到 Android 返回按钮意图时，会调用 [Navigator.maybePop]。使用此 mixin 可以确保返回按钮仍然遵循导航器中无页面路由的处理方式。

只有在计划于 [RouterDelegate.build] 中构建导航器时，才应使用此 mixin。

## 实例属性

### navigatorKey

无 setter
用于获取当前导航器的 key。

使用此 mixin 时，务必用这个 key 来创建导航器。
