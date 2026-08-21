---
title: TabPageSelectorIndicator
slug: TabPageSelectorIndicator-class
---

显示一个具有指定大小、边框样式、边框颜色和背景颜色的单个圆形。

由 [TabPageSelector] 使用，用于指示当前选中的页面。

## 构造函数

### new

```dart
const TabPageSelectorIndicator({
  super.key,
  required Color backgroundColor,
  required Color borderColor,
  required double size,
  BorderStyle borderStyle = BorderStyle.solid,
})
```

创建一个供 [TabPageSelector] 使用的指示器。

## 实例属性

### backgroundColor

指示器圆形的背景颜色。

### borderColor

指示器圆形的边框颜色。

### borderStyle

指示器圆形的边框样式。

如果未指定值，默认使用 [BorderStyle.solid]。

### size

指示器圆形的直径。
