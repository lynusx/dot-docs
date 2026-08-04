---
title: FlowDelegate
slug: FlowDelegate-class
---

A delegate that controls the appearance of a flow layout.

Flow layouts are optimized for moving children around the screen using transformation matrices. For optimal performance, construct the [FlowDelegate] with an [Animation] that ticks whenever the delegate wishes to change the transformation matrices for the children and avoid rebuilding the [Flow] widget itself every animation frame.

See also:

- [Flow]
- [RenderFlow]

## 构造函数

### new

```dart
const FlowDelegate({Listenable? repaint})
```

The flow will repaint whenever [repaint] notifies its listeners.

## 实例方法

### getConstraintsForChild

```dart
BoxConstraints getConstraintsForChild(
  int i,
  BoxConstraints constraints,
)
```

Override to control the layout constraints given to each child.

By default, the children will receive the given constraints, which are the constraints used to size the container. The children need not respect the given constraints, but they are required to respect the returned constraints. For example, the incoming constraints might require the container to have a width of exactly 100.0 and a height of exactly 100.0, but this function might give the children looser constraints that let them be larger or smaller than 100.0 by 100.0.

If this function depends on information other than the given constraints, override [shouldRelayout] to indicate when the container should relayout.

### getSize

```dart
Size getSize(BoxConstraints constraints)
```

Override to control the size of the container for the children.

By default, the flow will be as large as possible. If this function returns a size that does not respect the given constraints, the size will be adjusted to be as close to the returned size as possible while still respecting the constraints.

If this function depends on information other than the given constraints, override [shouldRelayout] to indicate when the container should relayout.

### paintChildren

```dart
void paintChildren(FlowPaintingContext context)
```

Override to paint the children of the flow.

Children can be painted in any order, but each child can be painted at most once. Although the container clips the children to its own bounds, it is more efficient to skip painting a child altogether rather than having it paint entirely outside the container's clip.

To paint a child, call [FlowPaintingContext.paintChild] on the given [FlowPaintingContext] (the `context` argument). The given context is valid only within the scope of this function call and contains information (such as the size of the container) that is useful for picking transformation matrices for the children.

If this function depends on information other than the given context, override [shouldRepaint] to indicate when the container should relayout.

### shouldRelayout

```dart
bool shouldRelayout(covariant FlowDelegate oldDelegate)
```

Override this method to return true when the children need to be laid out. This should compare the fields of the current delegate and the given oldDelegate and return true if the fields are such that the layout would be different.

### shouldRepaint

```dart
bool shouldRepaint(covariant FlowDelegate oldDelegate)
```

Override this method to return true when the children need to be repainted. This should compare the fields of the current delegate and the given oldDelegate and return true if the fields are such that paintChildren would act differently.

The delegate can also trigger a repaint if the delegate provides the repaint animation argument to this object's constructor and that animation ticks. Triggering a repaint using this animation-based mechanism is more efficient than rebuilding the [Flow] widget to change its delegate.

The flow container might repaint even if this function returns false, for example if layout triggers painting (e.g., if [shouldRelayout] returns true).

### toString

```dart
String toString()
```

override
Override this method to include additional information in the debugging data printed by [debugDumpRenderTree] and friends.

By default, returns the [runtimeType] of the class.

