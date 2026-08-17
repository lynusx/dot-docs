---
title: RenderSliverPadding
slug: RenderSliverPadding-class
---

在各边施加内边距，从而向内收缩一个 [RenderSliver]。

[RenderSliverPadding] 对象会包裹其子级的 [SliverGeometry.layoutExtent]。传入的任何 [SliverConstraints.overlap] 都会被忽略，不会传递给子级。

{@macro flutter.rendering.RenderSliverEdgeInsetsPadding}

## 构造函数

### new

```dart
RenderSliverPadding({
  required EdgeInsetsGeometry padding,
  TextDirection? textDirection,
  RenderSliver? child,
})
```

创建一个在视口中向内收缩其子级的渲染对象。

[padding] 参数的内边距值必须为非负数。

## 实例属性

### padding

no setter
在每个维度上对子级施加的内边距量。

如果将其设为一个 [EdgeInsetsDirectional] 对象，则 [textDirection] 不能为 null。

### textDirection

no setter
用于解析 [padding] 的文本方向。

可以将其改为 null，但前提是 [padding] 已被改为不依赖方向的值。
