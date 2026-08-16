---
title: ListWheelViewport
slug: ListWheelViewport-class
---

一个以转轮方式展示部分子项的视口。

该视口通常与 [ListWheelScrollView] 搭配使用，它与 [Viewport] 类似，都是根据滚动偏移量和子项尺寸，在可滚动区域内展示部分子项。但它使用 [RenderListWheelViewport] 以转轮方式显示子项。

另请参阅：

- [ListWheelScrollView]，将该视口与可滚动组件结合起来的组件。
- [RenderListWheelViewport]，负责以转轮方式渲染子项的渲染对象（render object）。

## 构造函数

### new

```dart
const ListWheelViewport({
  Key? key,
  double diameterRatio = RenderListWheelViewport.defaultDiameterRatio,
  double perspective = RenderListWheelViewport.defaultPerspective,
  double offAxisFraction = 0.0,
  bool useMagnifier = false,
  double magnification = 1.0,
  double overAndUnderCenterOpacity = 1.0,
  required double itemExtent,
  double squeeze = 1.0,
  bool renderChildrenOutsideViewport = false,
  required ViewportOffset offset,
  required ListWheelChildDelegate childDelegate,
  Clip clipBehavior = Clip.hardEdge,
})
```

创建一个以转轮方式渲染子项的视口。

[diameterRatio] 参数默认为 2。

[perspective] 参数默认为 0.003。

必须提供以像素为单位的 [itemExtent] 参数，且必须为正数。

[clipBehavior] 参数默认为 [Clip.hardEdge]。

[renderChildrenOutsideViewport] 参数默认为 false，且不能为 null。

必须提供 [offset] 参数。

## 实例属性

### childDelegate

惰性实例化子项的委托。

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.hardEdge]。

### diameterRatio

{@macro flutter.rendering.RenderListWheelViewport.diameterRatio}

### itemExtent

{@macro flutter.rendering.RenderListWheelViewport.itemExtent}

### magnification

{@macro flutter.rendering.RenderListWheelViewport.magnification}

### offAxisFraction

{@macro flutter.rendering.RenderListWheelViewport.offAxisFraction}

### offset

描述视口中应显示内容的 [ViewportOffset] 对象。

### overAndUnderCenterOpacity

{@macro flutter.rendering.RenderListWheelViewport.overAndUnderCenterOpacity}

### perspective

{@macro flutter.rendering.RenderListWheelViewport.perspective}

### renderChildrenOutsideViewport

{@macro flutter.rendering.RenderListWheelViewport.renderChildrenOutsideViewport}

### squeeze

{@macro flutter.rendering.RenderListWheelViewport.squeeze}

默认为 1。

### useMagnifier

{@macro flutter.rendering.RenderListWheelViewport.useMagnifier}
