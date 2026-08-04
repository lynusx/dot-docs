---
title: PageRoute
slug: PageRoute-class
---

A modal route that replaces the entire screen.

The [PageRouteBuilder] subclass provides a way to create a [PageRoute] using callbacks rather than by defining a new class via subclassing.

If `barrierDismissible` is true, then pressing the escape key on the keyboard will cause the current route to be popped with null as the value.

See also:

- [Route], which documents the meaning of the `T` generic type argument.

## 构造函数

### new

```dart
PageRoute({
  RouteSettings? settings,
  bool? requestFocus,
  TraversalEdgeBehavior? traversalEdgeBehavior,
  TraversalEdgeBehavior? directionalTraversalEdgeBehavior,
  bool fullscreenDialog = false,
  bool allowSnapshotting = true,
  bool barrierDismissible = false,
})
```

Creates a modal route that replaces the entire screen.

## 实例属性

### fullscreenDialog
override
{@template flutter.widgets.PageRoute.fullscreenDialog}
Whether this page route is a full-screen dialog.

In Material and Cupertino, being fullscreen has the effects of making the app bars have a close button instead of a back button. On iOS, dialogs transitions animate differently and are also not closeable with the back swipe gesture.
{@endtemplate}

