---
title: TabPageSelector
slug: TabPageSelector-class
---

使用 [TabPageSelectorIndicator] 显示一行小圆形指示器，每个标签对应一个。

可以在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=Q628ue9Cq7U)上进一步了解 [TabPageSelector]。

被选中标签的指示器会高亮显示。通常与 [TabBarView] 搭配使用。

如果未提供 [TabController]，则祖先节点中必须有一个 [DefaultTabController]。

## 构造函数

### new

```dart
const TabPageSelector({
  super.key,
  TabController? controller,
  double indicatorSize = 12.0,
  Color? color,
  Color? selectedColor,
  BorderStyle? borderStyle,
})
```

创建一个用于指示当前选中标签的紧凑型组件。

## 实例属性

### borderStyle

指示器圆形的边框样式。

如果未指定值，默认使用 [BorderStyle.solid]。

### color

未选中页面对应指示器圆形的填充颜色。

如果此参数为 null，则指示器使用 [Colors.transparent] 填充。

### controller

此组件的选中状态和动画状态。

如果未提供 [TabController]，则使用 [DefaultTabController.of] 的值。

### indicatorSize

指示器圆形的直径（默认值为 12.0）。

### selectedColor

选中页面对应指示器圆形的填充颜色，以及所有指示器圆形的边框颜色。

如果此参数为 null，则指示器使用主题的 [ColorScheme.secondary] 填充。
