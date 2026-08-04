---
title: RenderObjectToWidgetAdapter
slug: RenderObjectToWidgetAdapter-class
---

A bridge from a [RenderObject] to an [Element] tree.

The given container is the [RenderObject] that the [Element] tree should be inserted into. It must be a [RenderObject] that implements the [RenderObjectWithChildMixin] protocol. The type argument `T` is the kind of [RenderObject] that the container expects as its child.

The [RenderObjectToWidgetAdapter] is an alternative to [RootWidget] for bootstrapping an element tree. Unlike [RootWidget] it requires the existence of a render tree (the [container]) to attach the element tree to.

## 构造函数

### new

```dart
RenderObjectToWidgetAdapter({
  Widget? child,
  required RenderObjectWithChildMixin<T> container,
  String? debugShortDescription,
})
```

Creates a bridge from a [RenderObject] to an [Element] tree.

## 实例属性

### child
The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### container
The [RenderObject] that is the parent of the [Element] created by this widget.

### debugShortDescription
A short description of this widget used by debugging aids.

## 实例方法

### attachToRenderTree

```dart
RenderObjectToWidgetElement<T> attachToRenderTree(
  BuildOwner owner, [
  RenderObjectToWidgetElement<T>? element,
])
```

Inflate this widget and actually set the resulting [RenderObject] as the child of [container].

If `element` is null, this function will create a new element. Otherwise, the given element will have an update scheduled to switch to this widget.

