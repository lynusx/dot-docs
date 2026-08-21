---
title: NavigationIndicator
slug: NavigationIndicator-class
---

Material 3 [NavigationBar] 和 [NavigationRail] 组件的选中指示器。

当 [animation] 为 0 时，指示器不显示。随着 [animation] 从 0 增长到 1，指示器会沿 x 轴放大显示。

在 Material 3 导航栏中，此指示器用于图标背后的 [Stack] 组件中，以高亮显示选中的目的地。

## 构造函数

### new

```dart
const NavigationIndicator({
  super.key,
  required Animation<double> animation,
  Color? color,
  double width = _kIndicatorWidth,
  double height = _kIndicatorHeight,
  BorderRadius borderRadius = const BorderRadius.all(Radius.circular(16)),
  ShapeBorder? shape,
})
```

构建一个指示器，通常用于导航栏目的地图标背后的堆叠层中。

## 实例属性

### animation

决定指示器的缩放比例。

当 [animation] 为 0 时，指示器不显示。随着 [animation] 从 0 增长到 1，指示器会放大显示。

### borderRadius

指示器形状的圆角半径。

用于为指示器创建一个 [RoundedRectangleBorder] 形状。如果 [shape] 非 null，则忽略此属性。

默认值为 `BorderRadius.circular(16)`。

### color

此指示器的填充颜色。

如果为 null，默认值为 [ColorScheme.secondary]。

### height

此指示器的高度。

默认值为 `32`。

### shape

指示器的形状。

如果非 null，将用作绘制指示器背景所使用的形状。如果为 null，则使用带有 [borderRadius] 的 [RoundedRectangleBorder]。

### width

此指示器的宽度。

默认值为 `64`。
