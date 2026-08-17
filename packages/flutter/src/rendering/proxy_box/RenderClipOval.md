---
title: RenderClipOval
slug: RenderClipOval-class
---

使用椭圆裁剪其子组件。

默认情况下，会在其布局尺寸内嵌入一个轴对齐的椭圆，并阻止子组件在该椭圆之外绘制内容，但可以通过自定义 [clipper] 来定制裁剪椭圆的大小和位置。

## 构造函数

### new

```dart
RenderClipOval({
  RenderBox? child,
  CustomClipper<T>? clipper,
  Clip clipBehavior,
})
```

创建一个椭圆形裁剪。

如果 [clipper] 为 null，椭圆将嵌入子组件的布局尺寸和位置中。

如果 [clipBehavior] 为 [Clip.none]，则不应用任何裁剪。
