---
title: InkSplash
slug: InkSplash-class
---

对一块 [Material] 上用户输入所做出的一种视觉反应效果。

一种圆形的墨水效果，其原点从输入触摸点开始，半径从零逐渐扩大。

此对象很少被直接创建。与其直接创建墨水飞溅效果，不如考虑使用 [InkResponse] 或 [InkWell] 组件，它们会利用手势（如点击和长按）来触发墨水飞溅效果。

另请参阅：

- [InkRipple]，一种墨水飞溅效果，其扩散速度比此类更快。
- [InkResponse]，利用手势在父级 [Material] 中触发墨水高亮和墨水飞溅效果。
- [InkWell]，一种矩形的 [InkResponse]（最常见的墨水响应类型）。
- [Material]，墨水飞溅效果被绘制于其上的组件。
- [InkHighlight]，一种墨水效果，用于强调 [Material] 的某个部分。
- [Ink]，一个便捷组件，用于在 Material 组件上绘制图像和其他装饰。

## 构造函数

### new

```dart
InkSplash({
  required MaterialInkController controller,
  required RenderBox referenceBox,
  required TextDirection _textDirection,
  Offset? position,
  required Color color,
  bool containedInkWell = false,
  RectCallback? rectCallback,
  BorderRadius? borderRadius,
  super.customBorder,
  double? radius,
  VoidCallback? onRemoved,
})
```

开始一个飞溅效果，其中心位于相对于 [referenceBox] 的指定位置。

[controller] 参数通常通过 `Material.of(context)` 获取。

如果 `containedInkWell` 为 true，飞溅效果的尺寸将适配响应区域矩形，并在绘制时裁剪到该区域内。该响应区域矩形是 `rectCallback`（如果提供）返回的区域，否则为 [referenceBox] 的边界。

如果 `containedInkWell` 为 false，则 `rectCallback` 应为 null。此时墨水飞溅效果仅裁剪到 [Material] 的边缘，这是默认行为。

飞溅效果被移除时，将调用 `onRemoved`。

## 静态属性

### splashFactory

用于为 [InkWell]、[InkResponse]、material [Theme] 或 [ButtonStyle] 指定这种类型的墨水飞溅效果。
