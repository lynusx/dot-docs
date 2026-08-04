---
title: SliverMultiBoxAdaptorWidget
slug: SliverMultiBoxAdaptorWidget-class
---

A base class for slivers that have multiple box children.

Helps subclasses build their children lazily using a [SliverChildDelegate].

The widgets returned by the [delegate] are cached and the delegate is only consulted again if it changes and the new delegate's [SliverChildDelegate.shouldRebuild] method returns true.

## 构造函数

### new

```dart
const SliverMultiBoxAdaptorWidget({
  Key? key,
  required SliverChildDelegate delegate,
})
```

Initializes fields for subclasses.

## 实例属性

### delegate
{@template flutter.widgets.SliverMultiBoxAdaptorWidget.delegate}
The delegate that provides the children for this widget.

The children are constructed lazily using this delegate to avoid creating more children than are visible through the [Viewport].

## Using more than one delegate in a [Viewport]

If multiple delegates are used in a single scroll view, the first child of each delegate will always be laid out, even if it extends beyond the currently viewable area. This is because at least one child is required in order to estimate the max scroll offset for the whole scroll view, as it uses the currently built children to estimate the remaining children's extent.

See also:

- [SliverChildBuilderDelegate] and [SliverChildListDelegate], which are commonly used subclasses of [SliverChildDelegate] that use a builder callback and an explicit child list, respectively.
{@endtemplate}

## 实例方法

### estimateMaxScrollOffset

```dart
double? estimateMaxScrollOffset(
  SliverConstraints? constraints,
  int firstIndex,
  int lastIndex,
  double leadingScrollOffset,
  double trailingScrollOffset,
)
```

Returns an estimate of the max scroll extent for all the children.

Subclasses should override this function if they have additional information about their max scroll extent.

This is used by [SliverMultiBoxAdaptorElement] to implement part of the [RenderSliverBoxChildManager] API.

The default implementation defers to [delegate] via its [SliverChildDelegate.estimateMaxScrollOffset] method.

