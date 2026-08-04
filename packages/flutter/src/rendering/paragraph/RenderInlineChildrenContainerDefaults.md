---
title: RenderInlineChildrenContainerDefaults
slug: RenderInlineChildrenContainerDefaults-mixin
---

A mixin that provides useful default behaviors for text [RenderBox]es ([RenderParagraph] and [RenderEditable] for example) with inline content children managed by the [ContainerRenderObjectMixin] mixin.

This mixin assumes every child managed by the [ContainerRenderObjectMixin] mixin corresponds to a [PlaceholderSpan], and they are organized in logical order of the text (the order each [PlaceholderSpan] is encountered when the user reads the text).

To use this mixin in a [RenderBox] class:

- Call [layoutInlineChildren] in the `performLayout` and `computeDryLayout` implementation, and during intrinsic size calculations, to get the size information of the inline widgets as a `List` of `PlaceholderDimensions`. Determine the positioning of the inline widgets (which is usually done by a [TextPainter] using its line break algorithm).

- Call [positionInlineChildren] with the positioning information of the inline widgets.

- Implement [RenderBox.applyPaintTransform], optionally with [defaultApplyPaintTransform].

- Call [paintInlineChildren] in [RenderBox.paint] to paint the inline widgets.

- Call [hitTestInlineChildren] in [RenderBox.hitTestChildren] to hit test the inline widgets.

See also:

- [WidgetSpan.extractFromInlineSpan], a helper function for extracting [WidgetSpan]s from an [InlineSpan] tree.

## 实例方法

### defaultApplyPaintTransform

```dart
void defaultApplyPaintTransform(RenderBox child, Matrix4 transform)
```

Applies the transform that would be applied when painting the given child to the given matrix.

Render children whose [TextParentData.offset] is null zeros out the `transform` to indicate they're invisible thus should not be painted.

### hitTestInlineChildren

```dart
bool hitTestInlineChildren(BoxHitTestResult result, Offset position)
```

Performs a hit test on each inline child.

Render children whose [TextParentData.offset] is null will be skipped by this method.

### layoutInlineChildren

```dart
List<PlaceholderDimensions> layoutInlineChildren(
  double maxWidth,
  ChildLayouter layoutChild,
  ChildBaselineGetter getChildBaseline,
)
```

Computes the layout for every inline child using the `maxWidth` constraint.

Returns a list of [PlaceholderDimensions], representing the layout results for each child managed by the [ContainerRenderObjectMixin] mixin.

The `getChildBaseline` parameter and the `layoutChild` parameter must be consistent: if `layoutChild` computes the size of the child without modifying the actual layout of that child, then `getChildBaseline` must also be "dry", and vice versa.

Since this method does not impose a maximum height constraint on the inline children, some children may become taller than this [RenderBox].

See also:

- [TextPainter.setPlaceholderDimensions], the method that usually takes the layout results from this method as the input.

### paintInlineChildren

```dart
void paintInlineChildren(PaintingContext context, Offset offset)
```

Paints each inline child.

Render children whose [TextParentData.offset] is null will be skipped by this method.

### positionInlineChildren

```dart
void positionInlineChildren(List<ui.TextBox> boxes)
```

Positions each inline child according to the coordinates provided in the `boxes` list.

The `boxes` list must be in logical order, which is the order each child is encountered when the user reads the text. Usually the length of the list equals [childCount], but it can be less than that, when some children are omitted due to ellipsing. It never exceeds [childCount].

See also:

- [TextPainter.inlinePlaceholderBoxes], the method that can be used to get the input `boxes`.

