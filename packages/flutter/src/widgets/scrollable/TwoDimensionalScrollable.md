---
title: TwoDimensionalScrollable
slug: TwoDimensionalScrollable-class
---

A widget that manages scrolling in both the vertical and horizontal dimensions and informs the [TwoDimensionalViewport] through which the content is viewed.

[TwoDimensionalScrollable] implements the interaction model for a scrollable widget in both the vertical and horizontal axes, including gesture recognition, but does not have an opinion about how the [TwoDimensionalViewport], which actually displays the children, is constructed.

It's rare to construct a [TwoDimensionalScrollable] directly. Instead, consider subclassing [TwoDimensionalScrollView], which combines scrolling, viewporting, and a layout model in both dimensions.

See also:

- [TwoDimensionalScrollView], an abstract base class for displaying a scrolling array of children in both directions.
- [TwoDimensionalViewport], which can be used to customize the child layout model.

## 构造函数

### new

```dart
const TwoDimensionalScrollable({
  Key? key,
  required ScrollableDetails horizontalDetails,
  required ScrollableDetails verticalDetails,
  required TwoDimensionalViewportBuilder viewportBuilder,
  ScrollIncrementCalculator? incrementCalculator,
  String? restorationId,
  bool excludeFromSemantics = false,
  DiagonalDragBehavior diagonalDragBehavior = DiagonalDragBehavior.none,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  HitTestBehavior hitTestBehavior = HitTestBehavior.opaque,
})
```

Creates a widget that scrolls in two dimensions.

The [horizontalDetails], [verticalDetails], and [viewportBuilder] must not be null.

## 静态方法

### maybeOf

```dart
TwoDimensionalScrollableState? maybeOf(BuildContext context)
```

The state from the closest instance of this class that encloses the given context, or null if none is found.

Typical usage is as follows:

```dart
TwoDimensionalScrollableState? scrollable = TwoDimensionalScrollable.maybeOf(context);
```

Calling this method will create a dependency on the closest [TwoDimensionalScrollable] in the [context]. The internal [Scrollable]s can be accessed through [TwoDimensionalScrollableState.verticalScrollable] and [TwoDimensionalScrollableState.horizontalScrollable].

Alternatively, [Scrollable.maybeOf] can be used by providing the desired [Axis] to the `axis` parameter.

See also:

- [TwoDimensionalScrollable.of], which is similar to this method, but asserts if no [Scrollable] ancestor is found.

### of

```dart
TwoDimensionalScrollableState of(BuildContext context)
```

The state from the closest instance of this class that encloses the given context.

Typical usage is as follows:

```dart
TwoDimensionalScrollableState scrollable = TwoDimensionalScrollable.of(context);
```

Calling this method will create a dependency on the closest [TwoDimensionalScrollable] in the [context]. The internal [Scrollable]s can be accessed through [TwoDimensionalScrollableState.verticalScrollable] and [TwoDimensionalScrollableState.horizontalScrollable].

If no [TwoDimensionalScrollable] ancestor is found, then this method will assert in debug mode, and throw an exception in release mode.

Alternatively, [Scrollable.of] can be used by providing the desired [Axis] to the `axis` parameter.

See also:

- [TwoDimensionalScrollable.maybeOf], which is similar to this method, but returns null if no [TwoDimensionalScrollable] ancestor is found.

## 实例属性

### diagonalDragBehavior
How scrolling gestures should lock to one axis, or allow free movement in both axes.

### dragStartBehavior
{@macro flutter.widgets.scrollable.dragStartBehavior}

This value applies in both axes.

### excludeFromSemantics
{@macro flutter.widgets.scrollable.excludeFromSemantics}

This value applies to both axes.

### hitTestBehavior
{@macro flutter.widgets.scrollable.hitTestBehavior}

This value applies to both axes.

### horizontalDetails
The configuration of the horizontal [Scrollable].

These [ScrollableDetails] can be used to set the [AxisDirection], [ScrollController], [ScrollPhysics] and more for the horizontal axis.

### incrementCalculator
{@macro flutter.widgets.Scrollable.incrementCalculator}

This value applies in both axes.

### restorationId
{@macro flutter.widgets.scrollable.restorationId}

Internally, the [TwoDimensionalScrollable] will introduce a [RestorationScope] that will be assigned this value. The two [Scrollable]s within will then be given unique IDs within this scope.

### verticalDetails
The configuration of the vertical [Scrollable].

These [ScrollableDetails] can be used to set the [AxisDirection], [ScrollController], [ScrollPhysics] and more for the vertical axis.

### viewportBuilder
Builds the viewport through which the scrollable content is displayed.

A [TwoDimensionalViewport] uses two given [ViewportOffset]s to determine which part of its content is actually visible through the viewport.

See also:

- [TwoDimensionalViewport], which is a viewport that displays a span of widgets in both dimensions.

