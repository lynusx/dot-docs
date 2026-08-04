---
title: AutomaticKeepAliveClientMixin
slug: AutomaticKeepAliveClientMixin-mixin
---

A mixin with convenience methods for clients of [AutomaticKeepAlive]. It is used with [State] subclasses to manage keep-alive behavior in lazily built lists.

This mixin simplifies interaction with [AutomaticKeepAlive] by automatically sending [KeepAliveNotification]s when necessary. Subclasses must implement [wantKeepAlive] to indicate whether the widget should be kept alive and call [updateKeepAlive] whenever its value changes.

The mixin internally manages a [KeepAliveHandle], which is used to notify the nearest [AutomaticKeepAlive] ancestor of changes in keep-alive requirements. [AutomaticKeepAlive] listens for [KeepAliveNotification]s sent by this mixin and dynamically wraps the subtree in a [KeepAlive] widget to preserve its state when it is no longer visible in the viewport.

Subclasses must implement [wantKeepAlive], and their [build] methods must call `super.build` (though the return value should be ignored).

Then, whenever [wantKeepAlive]'s value changes (or might change), the subclass should call [updateKeepAlive].

The type argument `T` is the type of the [StatefulWidget] subclass of the [State] into which this class is being mixed.

The [SliverChildBuilderDelegate] and [SliverChildListDelegate] delegates, used with [SliverList] and [SliverGrid], as well as the scroll view counterparts [ListView] and [GridView], have an `addAutomaticKeepAlives` feature, which is enabled by default. This feature inserts [AutomaticKeepAlive] widgets around each child, which in turn configure [KeepAlive] widgets in response to [KeepAliveNotification]s.

The same `addAutomaticKeepAlives` feature is supported by [TwoDimensionalChildBuilderDelegate] and [TwoDimensionalChildListDelegate].

{@tool dartpad}
This example demonstrates how to use the [AutomaticKeepAliveClientMixin] to keep the state of a widget alive even when it is scrolled out of view.

** See code in examples/api/lib/widgets/keep_alive/automatic_keep_alive_client_mixin.0.dart **
{@end-tool}

See also:

- [AutomaticKeepAlive], which listens to messages from this mixin.
- [KeepAliveNotification], the notifications sent by this mixin.
- [KeepAlive] which marks a child as needing to stay alive even when it's in a lazy list that would otherwise remove it.

## 实例属性

### wantKeepAlive
no setter
Whether the current instance should be kept alive.

Call [updateKeepAlive] whenever this getter's value changes.

## 实例方法

### updateKeepAlive

```dart
void updateKeepAlive()
```

Ensures that any [AutomaticKeepAlive] ancestors are in a good state, by firing a [KeepAliveNotification] or triggering the [KeepAliveHandle] as appropriate.

