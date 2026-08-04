---
title: RenderFlow
slug: RenderFlow-class
---

Implements the flow layout algorithm.

Flow layouts are optimized for repositioning children using transformation matrices.

The flow container is sized independently from the children by the [FlowDelegate.getSize] function of the delegate. The children are then sized independently given the constraints from the [FlowDelegate.getConstraintsForChild] function.

Rather than positioning the children during layout, the children are positioned using transformation matrices during the paint phase using the matrices from the [FlowDelegate.paintChildren] function. The children are thus repositioned efficiently by repainting the flow, skipping layout.

The most efficient way to trigger a repaint of the flow is to supply a repaint argument to the constructor of the [FlowDelegate]. The flow will listen to this animation and repaint whenever the animation ticks, avoiding both the build and layout phases of the pipeline.

See also:

- [FlowDelegate]
- [RenderStack]

## 构造函数

### new

```dart
RenderFlow({
  List<RenderBox>? children,
  required FlowDelegate delegate,
  Clip clipBehavior = Clip.hardEdge,
})
```

Creates a render object for a flow layout.

For optimal performance, consider using children that return true from [isRepaintBoundary].

## 实例属性

### clipBehavior
no setter
{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.hardEdge].

### delegate
no setter
The delegate that controls the transformation matrices of the children.

### delegate
When the delegate is changed to a new delegate with the same runtimeType as the old delegate, this object will call the delegate's [FlowDelegate.shouldRelayout] and [FlowDelegate.shouldRepaint] functions to determine whether the new delegate requires this object to update its layout or painting.

