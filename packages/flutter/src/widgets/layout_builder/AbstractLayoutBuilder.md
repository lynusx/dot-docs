---
title: AbstractLayoutBuilder
slug: AbstractLayoutBuilder-class
---

An abstract superclass for widgets that defer their building until layout.

Similar to the [Builder] widget except that the implementation calls the [builder] function at layout time and provides the [LayoutInfoType] that is required to configure the child widget subtree.

This is useful when the child widget tree relies on information that are only available during layout, and doesn't depend on the child's intrinsic size.

The [LayoutInfoType] should typically be immutable. The equality of the [LayoutInfoType] type is used by the implementation to avoid unnecessary rebuilds: if the new [LayoutInfoType] computed during layout is the same as (defined by `LayoutInfoType.==`) the previous [LayoutInfoType], the implementation will try to avoid calling the [builder] again unless [updateShouldRebuild] returns true. The corresponding [RenderObject] produced by this widget retains the most up-to-date [LayoutInfoType] for this purpose, which may keep a [LayoutInfoType] object in memory until the widget is removed from the tree.

Subclasses must return a [RenderObject] that mixes in [RenderAbstractLayoutBuilderMixin].

## 构造函数

### new

```dart
const AbstractLayoutBuilder({Key? key})
```

Creates a widget that defers its building until layout.

## 实例属性

### builder
no setter
Called at layout time to construct the widget tree.

The builder must not return null.

## 实例方法

### updateShouldRebuild

```dart
bool updateShouldRebuild(
  covariant AbstractLayoutBuilder<LayoutInfoType> oldWidget,
)
```

Whether [builder] needs to be called again even if the layout constraints are the same.

When this widget's configuration is updated, the [builder] callback most likely needs to be called to build this widget's child. However, subclasses may provide ways in which the widget can be updated without needing to rebuild the child. Such subclasses can use this method to tell the framework when the child widget should be rebuilt.

When this method is called by the framework, the newly configured widget is asked if it requires a rebuild, and it is passed the old widget as a parameter.

See also:

- [State.setState] and [State.didUpdateWidget], which talk about widget configuration changes and how they're triggered.
- [Element.update], the method that actually updates the widget's configuration.

