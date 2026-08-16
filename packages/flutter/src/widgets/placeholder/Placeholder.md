---
title: Placeholder
slug: Placeholder-class
---

一个绘制方框的组件，用于表示未来将添加其他组件的位置。

该组件在开发过程中很有用，可用于表明界面尚未完成。

默认情况下，该占位符会调整大小以适配其容器。如果该占位符处于无边界的空间中，它会根据给定的 [fallbackWidth] 和 [fallbackHeight] 来确定自身大小。

{@youtube 560 315 https://www.youtube.com/watch?v=LPe56fezmoo}

## 构造函数

### new

```dart
const Placeholder({
  Key? key,
  Color color = const Color(0xFF455A64),
  double strokeWidth = 2.0,
  double fallbackWidth = 400.0,
  double fallbackHeight = 400.0,
  Widget? child,
})
```

创建一个绘制方框的组件。

## 实例属性

### child

该占位符方框所包含的 [child]。

默认值为 null。

### color

用于绘制该占位符方框的颜色。

### fallbackHeight

当该占位符处于高度无边界的情况下所使用的高度。

另请参阅：

- [fallbackWidth]，作用相同，但用于水平方向。

### fallbackWidth

当该占位符处于宽度无边界的情况下所使用的宽度。

另请参阅：

- [fallbackHeight]，作用相同，但用于垂直方向。

### strokeWidth

该占位符方框中线条的宽度。
