---
title: PointerRouter
slug: PointerRouter-class
---

[PointerEvent] 事件的路由表。

## 实例属性

### debugGlobalRouteCount

无设置器
已注册的全局路由数量。

此属性仅在调试构建中有效。在发布构建中，访问它会抛出 [UnsupportedError]。

## 实例方法

### addGlobalRoute

```dart
void addGlobalRoute(PointerRoute route, [Matrix4? transform])
```

在路由表的全局条目中添加一条路由。

每当此对象路由一个 [PointerEvent] 时，都会调用该路由（route）。

在 [PointerRouter.route] 内部以重入方式添加的路由，会在路由下一个事件时生效。

### addRoute

```dart
void addRoute(int pointer, PointerRoute route, [Matrix4? transform])
```

向路由表中添加一条路由。

每当此对象路由与该指针对应的 [PointerEvent] 时，都会调用该路由（route）。

在 [PointerRouter.route] 内部以重入方式添加的路由，会在路由下一个事件时生效。

### removeGlobalRoute

```dart
void removeGlobalRoute(PointerRoute route)
```

从路由表的全局条目中移除一条路由。

移除后，路由 [PointerEvent] 时将不再调用该路由（route）。此路由必须此前是通过 [addGlobalRoute] 添加的。

在 [PointerRouter.route] 内部以重入方式移除的路由，会立即生效。

### removeRoute

```dart
void removeRoute(int pointer, PointerRoute route)
```

从路由表中移除一条路由。

移除后，路由与该指针对应的 [PointerEvent] 时将不再调用该路由（route）。此路由必须此前已被添加到该路由器中。

在 [PointerRouter.route] 内部以重入方式移除的路由，会立即生效。

### route

```dart
void route(PointerEvent event)
```

调用为此指针事件注册的路由。

路由按照它们被添加到 PointerRouter 对象的顺序被依次调用。
