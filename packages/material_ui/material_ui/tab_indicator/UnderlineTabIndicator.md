---
title: UnderlineTabIndicator
slug: UnderlineTabIndicator-class
---

与 [TabBar.indicator] 配合使用，在选中标签下方绘制一条水平线。

选中标签的下划线会相对于标签边界按 [insets] 内缩。[borderSide] 定义了线条的颜色和粗细。

可以使用 [TabBar.indicatorSize] 属性来定义指示器的边界：使用 [TabBarIndicatorSize.label] 时以（居中的）组件本身为准，使用 [TabBarIndicatorSize.tab] 时则以整个标签为准。

## 构造函数

### new

```dart
const UnderlineTabIndicator({
  BorderRadius? borderRadius,
  BorderSide borderSide = const BorderSide(width: 2.0, color: Colors.white),
  EdgeInsetsGeometry insets = EdgeInsets.zero,
})
```

创建一个下划线样式的选中标签指示器。

## 实例属性

### borderRadius

指示器圆角的半径。

如果此值非空，则绘制圆角矩形标签指示器，否则绘制矩形标签指示器。

### borderSide

选中标签下方绘制的水平线的颜色和粗细。

### insets

确定选中标签的下划线相对于标签边界的位置。

可以使用 [TabBar.indicatorSize] 属性来定义标签指示器的边界：使用 [TabBarIndicatorSize.label] 时以（居中的）标签组件本身为准，使用 [TabBarIndicatorSize.tab] 时则以整个标签为准。
