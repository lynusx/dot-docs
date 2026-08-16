---
title: paintBorder
slug: paintBorder-function
---

```dart
void paintBorder(
  Canvas canvas,
  Rect rect, {
  BorderSide top = BorderSide.none,
  BorderSide right = BorderSide.none,
  BorderSide bottom = BorderSide.none,
  BorderSide left = BorderSide.none,
})
```

在画布上给定矩形的四周绘制边框。

四条边可以独立指定，绘制顺序为上、右、下、左。仅当边框宽度和给定矩形的大小使得各边框边会相互重叠时，这一顺序才有意义。此函数不会对统一边框（即所有边配置相同的边框）的渲染做优化；若要渲染统一边框，请考虑直接使用 [Canvas.drawRect]。

另请参阅：

- [paintImage]，在画布上的矩形区域内绘制图像。
- [Border]，当边框不统一时，它会使用此函数绘制边框。
- [BoxDecoration]，使用 [Border] 类描述其边框。
