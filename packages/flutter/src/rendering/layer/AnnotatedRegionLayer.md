---
title: AnnotatedRegionLayer
slug: AnnotatedRegionLayer-class
---

一个组合图层（composited layer），用于为其子节点标注一个值。将此图层推入图层树是添加标注的常见方式。

标注（annotation）是一个可选的任意类型对象，附加到图层后，可以通过 [Layer.find] 或 [Layer.findAllAnnotations] 传入一个位置来获取。搜索过程是递归进行的，由"对某类标注不透明"这一概念控制，具体说明见 [Layer.findAnnotations] 的文档。

当标注搜索到达时，此图层会将同样的搜索委托给自己的每个子节点，同时遵循它们的不透明度设置。然后，如果满足以下所有限制条件，就会添加此图层自身的标注：

{@template flutter.rendering.AnnotatedRegionLayer.restrictions}

- 目标类型必须与被标注的类型 `T` 一致。
- 如果提供了 [size]，则目标位置必须落在由 [size] 和 [offset] 构成的矩形内。
  {@endtemplate}

如果任一子节点对某类标注不透明，或者 [opaque] 为 true 且此图层的标注已被添加，则此图层对该类标注也是不透明的。

## 构造函数

### new

```dart
AnnotatedRegionLayer(
  T value, {
  Size? size,
  Offset? offset,
  bool opaque = false,
})
```

创建一个新图层，用 [value] 标注其子节点。

## 实例属性

### offset

被标注对象的位置。

如果未提供，[offset] 默认为 [Offset.zero]；如果未设置 [size]，则会忽略此值。

[offset] 只会偏移裁剪矩形，不会影响绘制或标注搜索向其子节点的传播方式。

### opaque

在类型为 `T` 的标注搜索过程中，此图层的标注是否应该不透明，从而阻止对视觉上位于其后方的兄弟节点进行搜索。

如果 [opaque] 为 true，并且此图层确实添加了自己的标注 [value]，那么该图层在搜索过程中将始终保持不透明。

如果 [opaque] 为 false，或者此图层没有添加自己的标注，那么此图层的不透明度将取决于其子节点返回的值，也就是说，只要有任一子节点不透明，此图层就是不透明的。

[opaque] 默认为 false。

在 [Layer.find]（更具体地说，是 `onlyFirst: true` 的 [Layer.findAnnotations]）过程中，[opaque] 实际上没有意义，因为搜索过程会在找到第一个标注后跳过剩余的树。

另请参阅：

- [Layer.findAnnotations]，其中通过返回值解释了"对某类标注不透明"这一概念。
- [HitTestBehavior]，在渲染树中进行命中测试时，它控制着类似的逻辑。

### size

被标注对象的大小。

如果提供了 [size]，则只有当目标位置落在由 [size] 和 [offset] 构成的矩形内时，才能找到该标注。否则不应用此限制，裁剪只能由祖先图层完成。

### value

被标注的对象，如果满足所有限制条件，就会被添加到结果中。

## 实例方法

### findAnnotations

```dart
bool findAnnotations(
  AnnotationResult<S> result,
  Offset localPosition, {
  required bool onlyFirst,
})
```

override
在位置 `localPosition` 处搜索子树中类型为 `S` 的标注，如果符合条件，再添加标注 [value]。

此方法总是会搜索其子节点，如果任一子节点返回 `true`，则跳过其余子节点。无论子节点返回什么，此方法之后都会检查是否满足以下所有限制条件，若满足则添加此图层自身的标注：

{@macro flutter.rendering.AnnotatedRegionLayer.restrictions}

此搜索过程遵循 `onlyFirst` 参数：当 `onlyFirst` 为 true 时，搜索会在从子节点中找到第一个标注后立即停止，只有当子节点未给出任何标注时，才会检查此图层自身的标注。

如果任一子节点返回 `true`，或者 [opaque] 为 true 且此图层的标注已被添加，则返回值为 true。

有关图层标注、参数及返回值的说明，请参阅 [Layer.findAnnotations]。
