---
title: PointerRouter
slug: PointerRouter-class
---

A routing table for [PointerEvent] events.

## 实例属性

### debugGlobalRouteCount
no setter
The number of global routes that have been registered.

This is valid in debug builds only. In release builds, this will throw an [UnsupportedError].

## 实例方法

### addGlobalRoute

```dart
void addGlobalRoute(PointerRoute route, [Matrix4? transform])
```

Adds a route to the global entry in the routing table.

Whenever this object routes a [PointerEvent], call route.

Routes added reentrantly within [PointerRouter.route] will take effect when routing the next event.

### addRoute

```dart
void addRoute(int pointer, PointerRoute route, [Matrix4? transform])
```

Adds a route to the routing table.

Whenever this object routes a [PointerEvent] corresponding to pointer, call route.

Routes added reentrantly within [PointerRouter.route] will take effect when routing the next event.

### removeGlobalRoute

```dart
void removeGlobalRoute(PointerRoute route)
```

Removes a route from the global entry in the routing table.

No longer call route when routing a [PointerEvent]. Requires that this route was previously added via [addGlobalRoute].

Routes removed reentrantly within [PointerRouter.route] will take effect immediately.

### removeRoute

```dart
void removeRoute(int pointer, PointerRoute route)
```

Removes a route from the routing table.

No longer call route when routing a [PointerEvent] corresponding to pointer. Requires that this route was previously added to the router.

Routes removed reentrantly within [PointerRouter.route] will take effect immediately.

### route

```dart
void route(PointerEvent event)
```

Calls the routes registered for this pointer event.

Routes are called in the order in which they were added to the PointerRouter object.

