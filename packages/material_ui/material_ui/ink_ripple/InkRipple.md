---
title: InkRipple
slug: InkRipple-class
---

[Material] 上对用户输入的一种视觉反馈。

一种圆形的墨迹特效，其起点位于输入触点处，半径从最终半径的 60% 开始扩展。水波纹的起点会以动画形式移动到其 [referenceBox] 的中心。

此对象很少直接创建。与其直接创建一个 ink ripple，不如考虑使用 [InkResponse] 或 [InkWell] 组件，它们通过手势（例如点击和长按）触发墨迹波纹。当 [Theme] 的 [ThemeData.splashFactory] 为 [InkRipple.splashFactory] 时会使用此类。

另请参阅：

- [InkSplash]，一种扩展幅度比 ripple 更小的墨迹波纹特效。
- [InkResponse]，它使用手势在父级 [Material] 中触发墨迹高亮和墨迹波纹。
- [InkWell]，一种矩形的 [InkResponse]（最常见的墨迹响应类型）。
- [Material]，墨迹波纹绘制于其上的组件。
- [InkHighlight]，一种用于强调 [Material] 某一部分的墨迹特效。

## 构造函数

### new

```dart
InkRipple({
  required MaterialInkController controller,
  required RenderBox referenceBox,
  required Offset position,
  required Color color,
  required TextDirection _textDirection,
  bool containedInkWell = false,
  RectCallback? rectCallback,
  BorderRadius? borderRadius,
  super.customBorder,
  double? radius,
  VoidCallback? onRemoved,
})
```

开始一个水波纹，中心位于相对 [referenceBox] 的 [position] 处。

[controller] 参数通常通过 `Material.of(context)` 获取。

如果 [containedInkWell] 为 true，则水波纹会被调整为适配 well 矩形的大小，并在绘制时裁剪到该矩形范围内。well 矩形是 [rectCallback]（如果提供）返回的盒子，否则为 [referenceBox] 的边界。

如果 [containedInkWell] 为 false，则 [rectCallback] 应为 null。此时墨迹波纹仅会裁剪到 [Material] 的边缘，这是默认行为。

水波纹被移除时会调用 [onRemoved]。

## 静态属性

### splashFactory

用于为 [InkWell]、[InkResponse]、Material [Theme] 或 [ButtonStyle] 指定此类型的墨迹波纹。
