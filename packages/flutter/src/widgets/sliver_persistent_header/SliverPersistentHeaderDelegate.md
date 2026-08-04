---
title: SliverPersistentHeaderDelegate
slug: SliverPersistentHeaderDelegate-class
---

Delegate for configuring a [SliverPersistentHeader].

## 构造函数

### new

```dart
const SliverPersistentHeaderDelegate()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例属性

### maxExtent
no setter
The size of the header when it is not shrinking at the top of the viewport.

This must return a value equal to or greater than [minExtent].

This value should not change over the lifetime of the delegate. It should be based entirely on the constructor arguments passed to the delegate. See [shouldRebuild], which must return true if a new delegate would return a different value.

### minExtent
no setter
The smallest size to allow the header to reach, when it shrinks at the start of the viewport.

This must return a value equal to or less than [maxExtent].

This value should not change over the lifetime of the delegate. It should be based entirely on the constructor arguments passed to the delegate. See [shouldRebuild], which must return true if a new delegate would return a different value.

### showOnScreenConfiguration
no setter
Specifies how floating headers and pinned headers should behave in response to [RenderObject.showOnScreen] calls.

Defaults to null.

### snapConfiguration
no setter
Specifies how floating headers should animate in and out of view.

If the value of this property is null, then floating headers will not animate into place.

This is only used for floating headers (those with [SliverPersistentHeader.floating] set to true).

Defaults to null.

### stretchConfiguration
no setter
Specifies an [AsyncCallback] and offset for execution.

If the value of this property is null, then callback will not be triggered.

This is only used for stretching headers (those with [SliverAppBar.stretch] set to true).

Defaults to null.

### vsync
no setter
A [TickerProvider] to use when animating the header's size changes.

Must not be null if the persistent header is a floating header, and [snapConfiguration] or [showOnScreenConfiguration] is not null.

## 实例方法

### build

```dart
Widget build(
  BuildContext context,
  double shrinkOffset,
  bool overlapsContent,
)
```

The widget to place inside the [SliverPersistentHeader].

The `context` is the [BuildContext] of the sliver.

The `shrinkOffset` is a distance from [maxExtent] towards [minExtent] representing the current amount by which the sliver has been shrunk. When the `shrinkOffset` is zero, the contents will be rendered with a dimension of [maxExtent] in the main axis. When `shrinkOffset` equals the difference between [maxExtent] and [minExtent] (a positive number), the contents will be rendered with a dimension of [minExtent] in the main axis. The `shrinkOffset` will always be a positive number in that range.

The `overlapsContent` argument is true if subsequent slivers (if any) will be rendered beneath this one, and false if the sliver will not have any contents below it. Typically this is used to decide whether to draw a shadow to simulate the sliver being above the contents below it. Typically this is true when `shrinkOffset` is at its greatest value and false otherwise, but that is not guaranteed. See [NestedScrollView] for an example of a case where `overlapsContent`'s value can be unrelated to `shrinkOffset`.

### shouldRebuild

```dart
bool shouldRebuild(
  covariant SliverPersistentHeaderDelegate oldDelegate,
)
```

Whether this delegate is meaningfully different from the old delegate.

If this returns false, then the header might not be rebuilt, even though the instance of the delegate changed.

This must return true if `oldDelegate` and this object would return different values for [minExtent], [maxExtent], [snapConfiguration], or would return a meaningfully different widget tree from [build] for the same arguments.

