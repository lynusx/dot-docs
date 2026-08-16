---
title: RenderObjectToWidgetAdapter
slug: RenderObjectToWidgetAdapter-class
---

从 [RenderObject] 到 [Element] 树的桥梁。

给定的 container 是应插入 [Element] 树的 [RenderObject]。它必须是实现了 [RenderObjectWithChildMixin] 协议的 [RenderObject]。类型参数 `T` 是该 container 所期望其子级具有的 [RenderObject] 类型。

[RenderObjectToWidgetAdapter] 是用于引导构建 element 树的 [RootWidget] 的替代方案。与 [RootWidget] 不同，它需要已存在一棵 render 树（即 [container]）才能将 element 树附加到该树上。

## 构造函数

### new

```dart
RenderObjectToWidgetAdapter({
  Widget? child,
  required RenderObjectWithChildMixin<T> container,
  String? debugShortDescription,
})
```

创建一个从 [RenderObject] 到 [Element] 树的桥梁。

## 实例属性

### child

树中位于该组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### container

作为该组件所创建 [Element] 的父级的 [RenderObject]。

### debugShortDescription

调试工具用于该组件的简短描述。

## 实例方法

### attachToRenderTree

```dart
RenderObjectToWidgetElement<T> attachToRenderTree(
  BuildOwner owner, [
  RenderObjectToWidgetElement<T>? element,
])
```

扩展（inflate）该组件，并将生成的 [RenderObject] 实际设置为 [container] 的子级。

如果 `element` 为 null，该函数会创建一个新的 element；否则，会为给定的 element 安排一次更新，使其切换为该组件。
