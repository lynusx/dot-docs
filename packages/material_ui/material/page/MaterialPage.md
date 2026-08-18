---
title: MaterialPage
slug: MaterialPage-class
---

A page that creates a material style [PageRoute].

{@macro flutter.material.materialRouteTransitionMixin}

By default, when the created route is replaced by another, the previous route remains in memory. To free all the resources when this is not necessary, set [maintainState] to false.

The `fullscreenDialog` property specifies whether the created route is a fullscreen modal dialog. On iOS, those routes animate from the bottom to the top rather than horizontally.

The type `T` specifies the return type of the route which can be supplied as the route is popped from the stack via [Navigator.transitionDelegate] by providing the optional `result` argument to the [RouteTransitionRecord.markForPop] in the [TransitionDelegate.resolve].

See also:

- [MaterialPageRoute], which is the [PageRoute] version of this class

## 构造函数

### new

```dart
const MaterialPage({
  required Widget child,
  bool maintainState = true,
  bool fullscreenDialog = false,
  bool allowSnapshotting = true,
  LocalKey? key,
  bool canPop,
  PopInvokedWithResultCallback<T> onPopInvoked,
  String? name,
  Object? arguments,
  String? restorationId,
})
```

Creates a material page.

## 实例属性

### allowSnapshotting

{@macro flutter.widgets.TransitionRoute.allowSnapshotting}

### child

The content to be shown in the [Route] created by this page.

### fullscreenDialog

{@macro flutter.widgets.PageRoute.fullscreenDialog}

### maintainState

{@macro flutter.widgets.ModalRoute.maintainState}
