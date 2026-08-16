---
title: RenderObjectWidget
slug: RenderObjectWidget-class
---

[RenderObjectWidget] 为 [RenderObjectElement] 提供配置，而 [RenderObjectElement] 包装了 [RenderObject]，由 [RenderObject] 提供应用的实际渲染。

渲染对象组件通常不会直接继承 [RenderObjectWidget]，而是继承以下几种之一：

- [LeafRenderObjectWidget]：如果该组件没有子组件。
- [SingleChildRenderObjectWidget]：如果该组件恰好有一个子组件。
- [MultiChildRenderObjectWidget]：如果该组件接收一个子组件列表。
- [SlottedMultiChildRenderObjectWidget]：如果该组件将其子组件组织在不同的命名槽位中。

子类必须实现 [createRenderObject] 和 [updateRenderObject]。

## 构造函数

### new

```dart
const RenderObjectWidget({Key? key})
```

抽象的 const 构造函数。这个构造函数使子类能够提供 const 构造函数，以便在 const 表达式中使用。

## 实例方法

### createElement

```dart
RenderObjectElement createElement()
```

重写
RenderObjectWidget 总是膨胀（inflate）为一个 [RenderObjectElement] 子类。

### createRenderObject

```dart
RenderObject createRenderObject(BuildContext context)
```

使用此 [RenderObjectWidget] 所描述的配置，创建此 [RenderObjectWidget] 所代表的 [RenderObject] 类的实例。

这个方法不应该对渲染对象的子对象做任何处理。这应该改由重写了此对象的 [createElement] 方法所渲染出的对象中的 [RenderObjectElement.mount] 方法来处理。例如可参考 [SingleChildRenderObjectElement.mount]。

### didUnmountRenderObject

```dart
void didUnmountRenderObject(covariant RenderObject renderObject)
```

当一个此前与此组件关联的 RenderObject 从渲染树中移除时，会调用这个方法。传入的 [RenderObject] 类型将与此组件的 [createRenderObject] 方法所创建的类型相同。

### updateRenderObject

```dart
void updateRenderObject(
  BuildContext context,
  covariant RenderObject renderObject,
)
```

将此 [RenderObjectWidget] 所描述的配置复制到给定的 [RenderObject] 上，该对象的类型将与此对象的 [createRenderObject] 返回的类型相同。

这个方法不应该对渲染对象子对象的更新做任何处理。这应该改由重写了此对象的 [createElement] 方法所渲染出的对象中的 [RenderObjectElement.update] 方法来处理。例如可参考 [SingleChildRenderObjectElement.update]。
