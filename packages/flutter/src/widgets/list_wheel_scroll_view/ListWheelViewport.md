---
title: ListWheelViewport
slug: ListWheelViewport-class
---

A viewport showing a subset of children on a wheel.

Typically used with [ListWheelScrollView], this viewport is similar to [Viewport] in that it shows a subset of children in a scrollable based on the scrolling offset and the children's dimensions. But uses [RenderListWheelViewport] to display the children on a wheel.

See also:

- [ListWheelScrollView], widget that combines this viewport with a scrollable.
- [RenderListWheelViewport], the render object that renders the children on a wheel.

## 构造函数

### new

```dart
const ListWheelViewport({
  Key? key,
  double diameterRatio = RenderListWheelViewport.defaultDiameterRatio,
  double perspective = RenderListWheelViewport.defaultPerspective,
  double offAxisFraction = 0.0,
  bool useMagnifier = false,
  double magnification = 1.0,
  double overAndUnderCenterOpacity = 1.0,
  required double itemExtent,
  double squeeze = 1.0,
  bool renderChildrenOutsideViewport = false,
  required ViewportOffset offset,
  required ListWheelChildDelegate childDelegate,
  Clip clipBehavior = Clip.hardEdge,
})
```

Creates a viewport where children are rendered onto a wheel.

The [diameterRatio] argument defaults to 2.

The [perspective] argument defaults to 0.003.

The [itemExtent] argument in pixels must be provided and must be positive.

The [clipBehavior] argument defaults to [Clip.hardEdge].

The [renderChildrenOutsideViewport] argument defaults to false and must not be null.

The [offset] argument must be provided.

## 实例属性

### childDelegate
A delegate that lazily instantiates children.

### clipBehavior
{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.hardEdge].

### diameterRatio
{@macro flutter.rendering.RenderListWheelViewport.diameterRatio}

### itemExtent
{@macro flutter.rendering.RenderListWheelViewport.itemExtent}

### magnification
{@macro flutter.rendering.RenderListWheelViewport.magnification}

### offAxisFraction
{@macro flutter.rendering.RenderListWheelViewport.offAxisFraction}

### offset
[ViewportOffset] object describing the content that should be visible in the viewport.

### overAndUnderCenterOpacity
{@macro flutter.rendering.RenderListWheelViewport.overAndUnderCenterOpacity}

### perspective
{@macro flutter.rendering.RenderListWheelViewport.perspective}

### renderChildrenOutsideViewport
{@macro flutter.rendering.RenderListWheelViewport.renderChildrenOutsideViewport}

### squeeze
{@macro flutter.rendering.RenderListWheelViewport.squeeze}

Defaults to 1.

### useMagnifier
{@macro flutter.rendering.RenderListWheelViewport.useMagnifier}

