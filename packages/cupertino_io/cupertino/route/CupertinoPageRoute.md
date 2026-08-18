---
title: CupertinoPageRoute
slug: CupertinoPageRoute-class
---

A modal route that replaces the entire screen with an iOS transition.

{@macro flutter.cupertino.cupertinoRouteTransitionMixin}

By default, when a modal route is replaced by another, the previous route remains in memory. To free all the resources when this is not necessary, set [maintainState] to false.

The type `T` specifies the return type of the route which can be supplied as the route is popped from the stack via [Navigator.pop] when an optional `result` can be provided.

If `barrierDismissible` is true, then pressing the escape key on the keyboard will cause the current route to be popped with null as the value.

See also:

- [CupertinoRouteTransitionMixin], for a mixin that provides iOS transition for this modal route.
- [MaterialPageRoute], for an adaptive [PageRoute] that uses a platform-appropriate transition.
- [CupertinoPageScaffold], for applications that have one page with a fixed navigation bar on top.
- [CupertinoTabScaffold], for applications that have a tab bar at the bottom with multiple pages.
- [CupertinoPage], for a [Page] version of this class.

## 构造函数

### new

```dart
CupertinoPageRoute({
  required WidgetBuilder builder,
  String? title,
  RouteSettings? settings,
  bool? requestFocus,
  bool maintainState = true,
  bool fullscreenDialog,
  bool allowSnapshotting = true,
  bool barrierDismissible = false,
})
```

Creates a page route for use in an iOS designed app.

The [builder], [maintainState], and [fullscreenDialog] arguments must not be null.

## 实例属性

### builder

Builds the primary contents of the route.
