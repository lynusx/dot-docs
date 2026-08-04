---
title: SelectionContainerDelegate
slug: SelectionContainerDelegate-class
---

A delegate to handle [SelectionEvent]s for a [SelectionContainer].

This delegate needs to implement [SelectionRegistrar] to register [Selectable]s in the [SelectionContainer] subtree.

## 实例属性

### containerSize
no setter
Gets the size of the [SelectionContainer] of this delegate.

Can only be called after [SelectionContainer] is laid out.

### hasSize
no setter
Whether the [SelectionContainer] has undergone layout and has a size.

See also:

- [RenderBox.hasSize], which is used internally by this method.

## 实例方法

### getTransformFrom

```dart
Matrix4 getTransformFrom(Selectable child)
```

Gets the paint transform from the [Selectable] child to [SelectionContainer] of this delegate.

Returns a matrix that maps the [Selectable] paint coordinate system to the coordinate system of [SelectionContainer].

Can only be called after [SelectionContainer] is laid out.

### getTransformTo

```dart
Matrix4 getTransformTo(RenderObject? ancestor)
```

Gets the paint transform from the [SelectionContainer] of this delegate to the `ancestor`.

Returns a matrix that maps the [SelectionContainer] paint coordinate system to the coordinate system of `ancestor`.

If `ancestor` is null, this method returns a matrix that maps from the local paint coordinate system to the coordinate system of the [PipelineOwner.rootNode].

Can only be called after [SelectionContainer] is laid out.

