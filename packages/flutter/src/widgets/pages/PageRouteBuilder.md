---
title: PageRouteBuilder
slug: PageRouteBuilder-class
---

A utility class for defining one-off page routes in terms of callbacks.

Callers must define the [pageBuilder] function which creates the route's primary contents. To add transitions define the [transitionsBuilder] function.

The `T` generic type argument corresponds to the type argument of the created [Route] objects.

See also:

- [Route], which documents the meaning of the `T` generic type argument.

## 构造函数

### new

```dart
PageRouteBuilder({
  RouteSettings? settings,
  bool? requestFocus,
  required RoutePageBuilder pageBuilder,
  RouteTransitionsBuilder transitionsBuilder = _defaultTransitionsBuilder,
  Duration transitionDuration = const Duration(milliseconds: 300),
  Duration reverseTransitionDuration = const Duration(milliseconds: 300),
  bool opaque = true,
  bool barrierDismissible = false,
  Color? barrierColor,
  String? barrierLabel,
  bool maintainState = true,
  bool fullscreenDialog,
  bool allowSnapshotting = true,
})
```

Creates a route that delegates to builder callbacks.

## 实例属性

### pageBuilder
{@template flutter.widgets.pageRouteBuilder.pageBuilder}
Used to build the route's primary contents.

See [ModalRoute.buildPage] for complete definition of the parameters.
{@endtemplate}

### transitionsBuilder
{@template flutter.widgets.pageRouteBuilder.transitionsBuilder}
Used to build the route's transitions.

The [animation] argument drives this route's own entrance and exit transition. The [secondaryAnimation] argument drives transitions for this route when another route is pushed on top of it or popped from above it, if both routes allow transition coordination. See [TransitionRoute.canTransitionTo] and [TransitionRoute.canTransitionFrom].

See [ModalRoute.buildTransitions] for complete definition of the parameters.
{@endtemplate}

The default transition is a jump cut (i.e. no animation).

