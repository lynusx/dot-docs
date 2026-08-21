---
title: RoundSliderThumbShape
slug: RoundSliderThumbShape-class
---

[Slider] 滑块的默认形状。

在静止、按下、悬停和获得焦点这几种状态下都会显示阴影。

![一个包含 5 个分段的滑块组件，展示了圆形滑块形状。](https://flutter.github.io/assets-for-api-docs/assets/material/round_slider_thumb_shape.png)

另请参阅：

- [Slider]，包含由此形状定义的滑块。
- [SliderTheme]，可用于配置组件子树中所有滑块的滑块形状。

## 构造函数

### new

```dart
const RoundSliderThumbShape({
  double enabledThumbRadius = 10.0,
  double? disabledThumbRadius,
  double elevation = 1.0,
  double pressedElevation = 6.0,
})
```

创建一个绘制为圆形的滑块。

## 实例属性

### disabledThumbRadius

滑块处于禁用状态时，圆形滑块形状的首选半径。

如果未提供 disabledRadius，则其值等于 [enabledThumbRadius]。

### elevation

静止阴影高度（elevation）会为未按下的滑块添加阴影。

默认值为 1。

设为 0 表示无阴影。值越大，阴影越大。例如，值为 12 会产生非常大的阴影。

### enabledThumbRadius

滑块处于启用状态时，圆形滑块形状的首选半径。

如果未提供，则使用 Material Design 的默认值 10。

### pressedElevation

按下阴影高度会为被按下的滑块添加阴影。

默认值为 6。

设为 0 表示无阴影。值越大，阴影越大。例如，值为 12 会产生非常大的阴影。
