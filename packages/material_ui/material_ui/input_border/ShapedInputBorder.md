---
title: ShapedInputBorder
slug: ShapedInputBorder-class
---

在 [InputDecorator]（输入装饰器）的容器周围绘制自定义形状。

此边框允许将任意 [ShapeBorder] 用作输入装饰器的边框，在保留浮动标签间隙功能的同时，为自定义边框形状提供了最大的灵活性。

当输入装饰器的标签处于浮动状态时（例如因为其输入子组件获得了焦点），该标签会出现在边框轮廓的间隙中。

输入装饰器的"容器"是装饰器的帮助文本、错误文本和计数器上方可选的填充区域。

<callout-box>

此示例展示了如何将 [ShapedInputBorder] 与不同的 [ShapeBorder] 实现搭配使用。

{@macro material_ui.dartpad_guide}

{@example /example/lib/shaped_input_border/shaped_input_border.0.dart#body}

</callout-box>

另请参阅：

- [OutlineInputBorder]：传统的圆角矩形边框。
- [UnderlineInputBorder]：默认的 [InputDecorator] 边框，在输入装饰器容器的底部绘制一条水平线。
- [RoundedSuperellipseBorder]：可与此边框搭配使用，实现 iOS 风格的形状。
- [InputDecoration]：用于配置 [InputDecorator]。

## 构造函数

### new

```dart
const ShapedInputBorder({
  BorderSide borderSide = const BorderSide(),
  required ShapeBorder shape,
  double gapPadding = 4.0,
})
```

为 [InputDecorator] 创建一个自定义形状轮廓边框。

[shape] 参数定义自定义边框形状，可以是任意 [ShapeBorder]，例如 [RoundedSuperellipseBorder]、[StadiumBorder]、[BeveledRectangleBorder]，或者自定义形状。

如果 [borderSide] 参数为 [BorderSide.none]，则不会绘制边框。不过它仍会定义一个形状（若 [InputDecoration.filled] 为 true，则可以看到该形状）。

如果应用未指定值为 [BorderSide.none] 的 [borderSide] 参数，输入装饰器会根据当前主题和 [InputDecorator.isFocused] 状态，使用 [copyWith] 替换为自己的边框。

另请参阅：

- [InputDecoration.floatingLabelBehavior]：当 [borderSide] 为 [BorderSide.none] 时，应将其设置为 [FloatingLabelBehavior.never]。若保留为 [FloatingLabelBehavior.auto]，标签会超出容器范围，就像边框仍在绘制一样。

## 实例属性

### gapPadding

边框 [InputDecoration.labelText] 宽度间隙两侧的水平内边距。

[paint] 方法使用此值计算实际的间隙宽度。

### shape

边框的形状。

## 实例方法

### paint

```dart
void paint(
  Canvas canvas,
  Rect rect, {
  double? gapStart,
  double gapExtent = 0.0,
  double gapPercentage = 0.0,
  TextDirection? textDirection,
})
```

override
在 [rect] 周围绘制自定义形状。

[borderSide] 定义线条的颜色和粗细。

若 [gapExtent] 非空，边框的顶边可能会被一个间隙打断。此时间隙从 `gapStart - gapPadding` 处开始（假设 [textDirection] 为 [TextDirection.ltr]）。间隙的宽度为 `(gapPadding + gapExtent + gapPadding) * gapPercentage`。
