---
title: CupertinoPage
slug: CupertinoPage-class
---

A page that creates a cupertino style [PageRoute].

{@macro flutter.cupertino.cupertinoRouteTransitionMixin}

By default, when a created modal route is replaced by another, the previous route remains in memory. To free all the resources when this is not necessary, set [maintainState] to false.

The type `T` specifies the return type of the route which can be supplied as the route is popped from the stack via [Navigator.transitionDelegate] by providing the optional `result` argument to the [RouteTransitionRecord.markForPop] in the [TransitionDelegate.resolve].

See also:

- [CupertinoPageRoute], for a [PageRoute] version of this class.

## 构造函数

### new

```dart
const CupertinoPage({
  required Widget child,
  bool maintainState = true,
  String? title,
  bool fullscreenDialog = false,
  bool allowSnapshotting = true,
  bool canPop,
  PopInvokedWithResultCallback<T> onPopInvoked,
  LocalKey? key,
  String? name,
  Object? arguments,
  String? restorationId,
})
```

Creates a cupertino page.

## 实例属性

### allowSnapshotting

{@macro flutter.widgets.TransitionRoute.allowSnapshotting}

### child

The content to be shown in the [Route] created by this page.

### fullscreenDialog

{@macro flutter.widgets.PageRoute.fullscreenDialog}

### maintainState

{@macro flutter.widgets.ModalRoute.maintainState}

### title

{@macro flutter.cupertino.CupertinoRouteTransitionMixin.title}
