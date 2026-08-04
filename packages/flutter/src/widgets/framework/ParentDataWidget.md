---
title: ParentDataWidget
slug: ParentDataWidget-class
---

Base class for widgets that hook [ParentData] information to children of [RenderObjectWidget]s.

This can be used to provide per-child configuration for [RenderObjectWidget]s with more than one child. For example, [Stack] uses the [Positioned] parent data widget to position each child.

A [ParentDataWidget] is specific to a particular kind of [ParentData]. That class is `T`, the [ParentData] type argument.

{@tool snippet}

This example shows how you would build a [ParentDataWidget] to configure a `FrogJar` widget's children by specifying a [Size] for each one.

```dart
class FrogSize extends ParentDataWidget<FrogJarParentData> {
  const FrogSize({
    super.key,
    required this.size,
    required super.child,
  });

  final Size size;

  @override
  void applyParentData(RenderObject renderObject) {
    final FrogJarParentData parentData = renderObject.parentData! as FrogJarParentData;
    if (parentData.size != size) {
      parentData.size = size;
      final RenderFrogJar targetParent = renderObject.parent! as RenderFrogJar;
      targetParent.markNeedsLayout();
    }
  }

  @override
  Type get debugTypicalAncestorWidgetClass => FrogJar;
}
```
{@end-tool}

See also:

- [RenderObject], the superclass for layout algorithms.
- [RenderObject.parentData], the slot that this class configures.
- [ParentData], the superclass of the data that will be placed in [RenderObject.parentData] slots. The `T` type parameter for [ParentDataWidget] is a [ParentData].
- [RenderObjectWidget], the class for widgets that wrap [RenderObject]s.
- [StatefulWidget] and [State], for widgets that can build differently several times over their lifetime.

## 构造函数

### new

```dart
const ParentDataWidget({Key? key, required Widget child})
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例属性

### debugTypicalAncestorWidgetClass
no setter
Describes the [RenderObjectWidget] that is typically used to set up the [ParentData] that [applyParentData] will write to.

This is only used in error messages to tell users what widget typically wraps this [ParentDataWidget] through [debugTypicalAncestorWidgetDescription].

## Implementations

The returned Type should describe a subclass of `RenderObjectWidget`. If more than one Type is supported, use [debugTypicalAncestorWidgetDescription], which typically inserts this value but can be overridden to describe more than one Type.

```dart
  @override
  Type get debugTypicalAncestorWidgetClass => FrogJar;
```

If the "typical" parent is generic (`Foo<T>`), consider specifying either a typical type argument (e.g. `Foo<int>` if `int` is typically how the type is specialized), or specifying the upper bound (e.g. `Foo<Object?>`).

### debugTypicalAncestorWidgetDescription
no setter
Describes the [RenderObjectWidget] that is typically used to set up the [ParentData] that [applyParentData] will write to.

This is only used in error messages to tell users what widget typically wraps this [ParentDataWidget].

Returns [debugTypicalAncestorWidgetClass] by default as a String. This can be overridden to describe more than one Type of valid parent.

## 实例方法

### applyParentData

```dart
void applyParentData(RenderObject renderObject)
```

Write the data from this widget into the given render object's parent data.

The framework calls this function whenever it detects that the [RenderObject] associated with the [child] has outdated [RenderObject.parentData]. For example, if the render object was recently inserted into the render tree, the render object's parent data might not match the data in this widget.

Subclasses are expected to override this function to copy data from their fields into the [RenderObject.parentData] field of the given render object. The render object's parent is guaranteed to have been created by a widget of type `T`, which usually means that this function can assume that the render object's parent data object inherits from a particular class.

If this function modifies data that can change the parent's layout or painting, this function is responsible for calling [RenderObject.markNeedsLayout] or [RenderObject.markNeedsPaint] on the parent, as appropriate.

### debugCanApplyOutOfTurn

```dart
bool debugCanApplyOutOfTurn()
```

Whether the [ParentDataElement.applyWidgetOutOfTurn] method is allowed with this widget.

This should only return true if this widget represents a [ParentData] configuration that will have no impact on the layout or paint phase.

See also:

- [ParentDataElement.applyWidgetOutOfTurn], which verifies this in debug mode.

### debugIsValidRenderObject

```dart
bool debugIsValidRenderObject(RenderObject renderObject)
```

Checks if this widget can apply its parent data to the provided `renderObject`.

The [RenderObject.parentData] of the provided `renderObject` is typically set up by an ancestor [RenderObjectWidget] of the type returned by [debugTypicalAncestorWidgetClass].

This is called just before [applyParentData] is invoked with the same [RenderObject] provided to that method.

