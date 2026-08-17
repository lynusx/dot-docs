---
title: RenderPhysicalShape
slug: RenderPhysicalShape-class
---

创建一个物理形状图层，将其子组件裁剪成指定的 [Path]。

物理形状图层会根据其 [elevation] 投射阴影。

另请参阅：

- [RenderPhysicalModel]，针对圆角矩形和圆形做了优化。

## 构造函数

### new

```dart
RenderPhysicalShape({
  RenderBox? child,
  required CustomClipper<T>? clipper,
  Clip clipBehavior,
  double elevation = 0.0,
  required Color color,
  Color shadowColor = const Color(0xFF000000),
})
```

创建一个任意形状的裁剪。

[color] 和 [clipper] 参数是必需的。

[elevation] 参数必须为非负数。
