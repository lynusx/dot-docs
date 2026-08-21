---
title: OutlineInputBorder
slug: OutlineInputBorder-class
---

在 [InputDecorator]（输入装饰器）的容器周围绘制一个圆角矩形。

当输入装饰器的标签处于浮动状态时（例如因为其输入子组件获得了焦点），该标签会出现在边框轮廓的间隙中。

输入装饰器的"容器"是装饰器的帮助文本、错误文本和计数器上方可选的填充区域。

另请参阅：

- [UnderlineInputBorder]：默认的 [InputDecorator] 边框，在输入装饰器容器的底部绘制一条水平线。
- [ShapedInputBorder]：一种 [InputDecorator] 边框，在输入装饰器容器周围绘制自定义的 [ShapeBorder]。
- [InputDecoration]：用于配置 [InputDecorator]。

## 构造函数

### new

```dart
const OutlineInputBorder({
  BorderSide borderSide = const BorderSide(),
  BorderRadius borderRadius = const BorderRadius.all(Radius.circular(4.0)),
  double gapPadding = 4.0,
})
```

为 [InputDecorator] 创建一个圆角矩形轮廓边框。

如果 [borderSide] 参数为 [BorderSide.none]，则不会绘制边框。不过它仍会定义一个形状（若 [InputDecoration.filled] 为 true，则可以看到该形状）。

如果应用未指定值为 [BorderSide.none] 的 [borderSide] 参数，输入装饰器会根据当前主题和 [InputDecorator.isFocused] 状态，使用 [copyWith] 替换为自己的边框。

[borderRadius] 参数默认值是四个角都为 4.0 圆形半径。圆角半径必须是圆形的，即其 [Radius.x] 和 [Radius.y] 值必须相同。

另请参阅：

- [InputDecoration.floatingLabelBehavior]：当 [borderSide] 为 [BorderSide.none] 时，应将其设置为 [FloatingLabelBehavior.never]。若保留为 [FloatingLabelBehavior.auto]，标签会超出容器范围，就像边框仍在绘制一样。

## 实例属性

### borderRadius

边框圆角矩形各角的半径。

圆角半径必须是圆形的，即其 [Radius.x] 和 [Radius.y] 值必须相同。

### gapPadding

边框 [InputDecoration.labelText] 宽度间隙两侧的水平内边距。

[paint] 方法使用此值计算实际的间隙宽度。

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
使用 [borderRadius] 在 [rect] 周围绘制一个圆角矩形。

[borderSide] 定义线条的颜色和粗细。

若 [gapExtent] 非空，圆角矩形的顶边可能会被一个间隙打断。此时间隙从 `gapStart - gapPadding` 处开始（假设 [textDirection] 为 [TextDirection.ltr]）。间隙的宽度为 `(gapPadding + gapExtent + gapPadding) * gapPercentage`。
