---
title: RenderObjectWidget
slug: RenderObjectWidget-class
---

[RenderObjectWidget]s provide the configuration for [RenderObjectElement]s, which wrap [RenderObject]s, which provide the actual rendering of the application.

Usually, rather than subclassing [RenderObjectWidget] directly, render object widgets subclass one of:

- [LeafRenderObjectWidget], if the widget has no children.
- [SingleChildRenderObjectWidget], if the widget has exactly one child.
- [MultiChildRenderObjectWidget], if the widget takes a list of children.
- [SlottedMultiChildRenderObjectWidget], if the widget organizes its children in different named slots.

Subclasses must implement [createRenderObject] and [updateRenderObject].

## 构造函数

### new

```dart
const RenderObjectWidget({Key? key})
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### createElement

```dart
RenderObjectElement createElement()
```

override
RenderObjectWidgets always inflate to a [RenderObjectElement] subclass.

### createRenderObject

```dart
RenderObject createRenderObject(BuildContext context)
```

Creates an instance of the [RenderObject] class that this [RenderObjectWidget] represents, using the configuration described by this [RenderObjectWidget].

This method should not do anything with the children of the render object. That should instead be handled by the method that overrides [RenderObjectElement.mount] in the object rendered by this object's [createElement] method. See, for example, [SingleChildRenderObjectElement.mount].

### didUnmountRenderObject

```dart
void didUnmountRenderObject(covariant RenderObject renderObject)
```

This method is called when a RenderObject that was previously associated with this widget is removed from the render tree. The provided [RenderObject] will be of the same type as the one created by this widget's [createRenderObject] method.

### updateRenderObject

```dart
void updateRenderObject(
  BuildContext context,
  covariant RenderObject renderObject,
)
```

Copies the configuration described by this [RenderObjectWidget] to the given [RenderObject], which will be of the same type as returned by this object's [createRenderObject].

This method should not do anything to update the children of the render object. That should instead be handled by the method that overrides [RenderObjectElement.update] in the object rendered by this object's [createElement] method. See, for example, [SingleChildRenderObjectElement.update].

