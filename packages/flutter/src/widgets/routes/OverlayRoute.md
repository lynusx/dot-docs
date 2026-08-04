---
title: OverlayRoute
slug: OverlayRoute-class
---

A route that displays widgets in the [Navigator]'s [Overlay].

See also:

- [Route], which documents the meaning of the `T` generic type argument.

## 构造函数

### new

```dart
OverlayRoute({RouteSettings? settings, bool? requestFocus})
```

Creates a route that knows how to interact with an [Overlay].

## 实例属性

### finishedWhenPopped
no setter
Controls whether [didPop] calls [NavigatorState.finalizeRoute].

If true, this route removes its overlay entries during [didPop]. Subclasses can override this getter if they want to delay finalization (for example to animate the route's exit before removing it from the overlay).

Subclasses that return false from [finishedWhenPopped] are responsible for calling [NavigatorState.finalizeRoute] themselves.

## 实例方法

### createOverlayEntries

```dart
Iterable<OverlayEntry> createOverlayEntries()
```

Subclasses should override this getter to return the builders for the overlay.

