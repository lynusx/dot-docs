---
title: ProxyWidget
slug: ProxyWidget-class
---

A widget that has a child widget provided to it, instead of building a new widget.

Useful as a base class for other widgets, such as [InheritedWidget] and [ParentDataWidget].

See also:

- [InheritedWidget], for widgets that introduce ambient state that can be read by descendant widgets.
- [ParentDataWidget], for widgets that populate the [RenderObject.parentData] slot of their child's [RenderObject] to configure the parent widget's layout.
- [StatefulWidget] and [State], for widgets that can build differently several times over their lifetime.
- [StatelessWidget], for widgets that always build the same way given a particular configuration and ambient state.
- [Widget], for an overview of widgets in general.

## 构造函数

### new

```dart
const ProxyWidget({Key? key, required Widget child})
```

Creates a widget that has exactly one child widget.

## 实例属性

### child
The widget below this widget in the tree.

{@template flutter.widgets.ProxyWidget.child}
This widget can only have one child. To lay out multiple children, let this widget's child be a widget such as [Row], [Column], or [Stack], which have a `children` property, and then provide the children to that widget.
{@endtemplate}

