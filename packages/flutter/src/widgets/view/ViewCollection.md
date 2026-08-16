---
title: ViewCollection
slug: ViewCollection-class
---

一组兄弟 [View] 的集合。

该组件只能用在允许使用 [View] 组件的位置，即组件树的非渲染区域。在实际使用中，它可以用在组件树的根部（不嵌套于任何 [View] 组件之内）、用作另一个 [ViewCollection] 的子组件，或用在 [ViewAnchor] 组件的 [ViewAnchor.view] 插槽中。它不要求必须是这些组件的直接子组件；两者之间可以出现其他非 [RenderObjectWidget]（例如 [InheritedWidget]）。

同样地，该组件的 [views] 子组件必须是 [View]，但可以被包裹在额外的非 [RenderObjectWidget] 中（例如 [InheritedWidget]）。

另请参阅：

- [WidgetsBinding]：了解渲染区域和非渲染区域的说明。

## 构造函数

### new

```dart
const ViewCollection({Key? key, required List<Widget> views})
```

创建一个 [ViewCollection] 组件。

## 实例属性

### views

无 setter
该组件的 [View] 后代节点。

这些 [View] 可以被包裹在其他非 [RenderObjectWidget] 中（例如 [InheritedWidget]）。但是，[ViewCollection] 与下一个 [View] 组件之间不允许出现任何 [RenderObjectWidget]。
