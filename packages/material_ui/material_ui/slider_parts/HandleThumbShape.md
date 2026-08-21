---
title: HandleThumbShape
slug: HandleThumbShape-class
---

[Slider] 滑块的条形形状。

当 [Slider] 处于启用状态时，其滑块使用 [ColorScheme.primary] 颜色。当 [Slider] 处于禁用状态时，其滑块使用不透明度为 0.38 的 [ColorScheme.onSurface] 颜色。

滑块被按下时，其条形形状的宽度会缩小。

如果 [SliderThemeData.thumbSize] 为空，则滑块尺寸为宽度 4 像素、高度 44 像素。

这是 [Slider] 的默认滑块形状。如果 [ThemeData.useMaterial3] 为 false，则默认滑块形状为 [RoundSliderThumbShape]。

另请参阅：

- [Slider]，包含由此形状定义的光晕（overlay）。
- [SliderTheme]，可用于配置组件子树中所有滑块的光晕形状。

## 构造函数

### new

```dart
const HandleThumbShape()
```

创建一个绘制为条形的滑块。
