---
title: RenderClipPath
slug: RenderClipPath-class
---

使用路径裁剪其子组件。

接受一个委托对象，其主要方法返回一个路径，该路径用于阻止子组件在路径之外绘制内容。

按路径裁剪的开销较大。某些形状有经过优化的渲染对象可用：

- 若要裁剪成矩形，请考虑使用 [RenderClipRect]。
- 若要裁剪成椭圆或圆形，请考虑使用 [RenderClipOval]。
- 若要裁剪成圆角矩形，请考虑使用 [RenderClipRRect]。

## 构造函数

### new

```dart
RenderClipPath({
  RenderBox? child,
  CustomClipper<T>? clipper,
  Clip clipBehavior,
})
```

创建一个路径裁剪。

如果 [clipper] 为 null，裁剪范围将是一个匹配子组件布局尺寸和位置的矩形。不过与其使用这种默认方式，不如考虑使用 [RenderClipRect]，它能以更高效的方式实现相同的效果。

如果 [clipBehavior] 为 [Clip.none]，则不应用任何裁剪。
