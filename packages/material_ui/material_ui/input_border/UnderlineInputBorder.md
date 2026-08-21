---
title: UnderlineInputBorder
slug: UnderlineInputBorder-class
---

在 [InputDecorator]（输入装饰器）容器的底部绘制一条水平线，并定义容器的形状。

输入装饰器的"容器"是装饰器的帮助文本、错误文本和计数器上方可选的填充区域。

另请参阅：

- [OutlineInputBorder]：一种 [InputDecorator] 边框，在输入装饰器容器周围绘制一个圆角矩形。
- [InputDecoration]：用于配置 [InputDecorator]。

## 构造函数

### new

```dart
const UnderlineInputBorder({
  BorderSide borderSide = const BorderSide(),
  BorderRadius borderRadius = const BorderRadius.only(
    topLeft: Radius.circular(4.0),
    topRight: Radius.circular(4.0),
  ),
})
```

为 [InputDecorator] 创建一个下划线边框。

[borderSide] 参数默认为 [BorderSide.none]（不能为 null）。应用通常不会指定 [borderSide] 参数，因为输入装饰器会根据当前主题和 [InputDecorator.isFocused] 状态，使用 [copyWith] 替换为自己的边框。

[borderRadius] 参数默认值是左上角和右上角均为 4.0 圆形半径。

## 实例属性

### borderRadius

边框圆角矩形各角的半径。

当此边框与填充型输入装饰器搭配使用时（参见 [InputDecoration.filled]），边框半径既定义背景填充的形状，也定义下划线本身左下角和右下角的边缘。

默认情况下，左上角和右上角均为 4.0 圆形半径。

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
在 [rect] 的底部绘制一条水平线。

[borderSide] 定义线条的颜色和粗细。`textDirection`、`gap` 和 `textDirection` 参数会被忽略。
