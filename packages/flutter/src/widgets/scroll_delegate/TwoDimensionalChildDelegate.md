---
title: TwoDimensionalChildDelegate
slug: TwoDimensionalChildDelegate-class
---

A delegate that supplies children for scrolling in two dimensions.

A [TwoDimensionalScrollView] lazily constructs its box children to avoid creating more children than are visible through the [TwoDimensionalViewport]. Rather than receiving children as an explicit [List], it receives its children using a [TwoDimensionalChildDelegate].

As a ChangeNotifier, this delegate allows subclasses to notify its listeners (typically as a subclass of [RenderTwoDimensionalViewport]) to rebuild when aspects of the delegate change. When values returned by getters or builders on this delegate change, [notifyListeners] should be called. This signals to the [RenderTwoDimensionalViewport] that the getters and builders need to be re-queried to update the layout of children in the viewport.

See also:

- [TwoDimensionalChildBuilderDelegate], an concrete subclass of this that lazily builds children on demand.
- [TwoDimensionalChildListDelegate], an concrete subclass of this that uses a two dimensional array to layout children.

## 构造函数

### new

```dart
TwoDimensionalChildDelegate()
```

Creates a delegate that supplies children for scrolling in two dimensions.

## 实例方法

### build

```dart
Widget? build(
  BuildContext context,
  covariant ChildVicinity vicinity,
)
```

Returns the child with the given [ChildVicinity], which is described in terms of x and y indices.

Subclasses must implement this function and will typically wrap their children in [RepaintBoundary] widgets.

The values returned by this method are cached. To indicate that the widgets have changed, a new delegate must be provided, and the new delegate's [shouldRebuild] method must return true. Alternatively, calling [notifyListeners] will allow the same delegate to be used.

### shouldRebuild

```dart
bool shouldRebuild(
  covariant TwoDimensionalChildDelegate oldDelegate,
)
```

Called whenever a new instance of the child delegate class is provided.

If the new instance represents different information than the old instance, then the method should return true, otherwise it should return false.

If the method returns false, then the [build] call might be optimized away.

