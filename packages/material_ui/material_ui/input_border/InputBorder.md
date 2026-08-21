---
title: InputBorder
slug: InputBorder-class
---

定义 [InputDecorator]（输入装饰器）边框的外观。

输入装饰器的边框由 [InputDecoration.border] 指定。

边框相对于输入装饰器的"容器"绘制，该容器是装饰器的帮助文本、错误文本和计数器上方可选的填充区域。

输入边框由一条线装饰，其粗细和颜色由 [borderSide] 定义。当状态发生变化（例如获得或失去焦点）时，输入装饰器的渲染器会通过 [copyWith] 创建输入边框的新副本，以此实现边框外观的动画效果。

另请参阅：

- [UnderlineInputBorder]：默认的 [InputDecorator] 边框，在输入装饰器容器的底部绘制一条水平线。
- [OutlineInputBorder]：一种 [InputDecorator] 边框，在输入装饰器容器周围绘制一个圆角矩形。
- [InputDecoration]：用于配置 [InputDecorator]。

## 构造函数

### new

```dart
const InputBorder({BorderSide borderSide = BorderSide.none})
```

为 [InputDecorator] 创建一个边框。

应用通常不会指定 [borderSide] 参数，因为 [InputDecorator] 会根据当前主题和 [InputDecorator.isFocused] 状态，使用 [copyWith] 替换为自己的边框。

## 静态属性

### none

表示无输入边框。

将此值与 [InputDecoration.border] 搭配使用，即可指定不绘制任何边框。[InputDecoration.collapsed] 构造函数会将其边框设置为此值。

## 实例属性

### borderSide

定义边框线的颜色和粗细。

[InputDecorator] 会根据当前主题和 [InputDecorator.isFocused] 状态，使用 [copyWith] 创建其输入边框的副本。

### isOutline

no setter
如果此边框将包围 [InputDecorator] 的容器，则为 true。

此属性会影响容器内容的对齐方式。例如，当输入装饰器配置为 [OutlineInputBorder] 时，其标签会与容器居中对齐。

## 实例方法

### copyWith

```dart
InputBorder copyWith({BorderSide? borderSide})
```

使用指定的 `borderSide` 创建此输入边框的副本。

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
在 [canvas] 上绘制此输入边框。

[rect] 参数限定 [InputDecorator] 容器的边界。

额外的 `gap` 参数反映 [InputDecorator] 浮动标签的状态。当输入装饰器获得焦点时，其标签会向上动画移动，为输入的子组件腾出空间。[gapStart] 和 [gapExtent] 参数定义浮动标签的宽度区间，[gapPercentage] 定义动画的进度（0.0 至 1.0）。
