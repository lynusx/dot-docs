---
title: RenderClipRect
slug: RenderClipRect-class
---

使用矩形裁剪其子组件。

默认情况下，[RenderClipRect] 会阻止其子组件在自身边界之外绘制内容，但可以通过自定义 [clipper] 来定制裁剪矩形的大小和位置。

## 构造函数

### new

```dart
RenderClipRect({
  RenderBox? child,
  CustomClipper<T>? clipper,
  Clip clipBehavior,
})
```

创建一个矩形裁剪。

如果 [clipper] 为 null，裁剪范围将匹配子组件的布局尺寸和位置。

如果 [clipBehavior] 为 [Clip.none]，则不应用任何裁剪。
