---
title: RenderPhysicalModel
slug: RenderPhysicalModel-class
---

创建一个物理模型图层，将其子组件裁剪成圆角矩形。

物理模型图层会根据其 [elevation] 投射阴影。

## 构造函数

### new

```dart
RenderPhysicalModel({
  RenderBox? child,
  BoxShape shape = BoxShape.rectangle,
  Clip clipBehavior,
  BorderRadius? borderRadius,
  double elevation = 0.0,
  required Color color,
  Color shadowColor = const Color(0xFF000000),
})
```

创建一个圆角矩形裁剪。

[color] 是必需的。

[elevation] 参数必须为非负数。

## 实例属性

### borderRadius

无设置器
圆角的边框半径。

该值会被限制，使水平和垂直方向的半径之和不超过宽度/高度。

如果 [shape] 不是 [BoxShape.rectangle]，此属性会被忽略。

null 值会被当作 [BorderRadius.zero] 处理。

### shape

无设置器
该图层的形状。

默认值为 [BoxShape.rectangle]。[borderRadius] 会影响该矩形的角。
