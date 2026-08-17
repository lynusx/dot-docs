---
title: RenderDecoratedSliver
slug: RenderDecoratedSliver-class
---

在其子级绘制之前或之后绘制一个 [Decoration]。

如果子级的滚动范围为无限，则 [Decoration] 会一直绘制到底部缓存范围为止。

## 构造函数

### new

```dart
RenderDecoratedSliver({
  required Decoration decoration,
  DecorationPosition position = DecorationPosition.background,
  ImageConfiguration configuration = ImageConfiguration.empty,
})
```

创建一个带装饰的 sliver。

[decoration]、[position] 和 [configuration] 参数不能为 null。默认情况下，装饰绘制在子级后面。

[ImageConfiguration]（填入尺寸后）会被传给该装饰，以便它解析图像。

## 实例属性

### configuration

no setter
绘制时传给装饰的设置，以便它能正确解析图像。参见 [ImageProvider.resolve] 和 [BoxPainter.paint]。

方向敏感的 [Decoration] 在绘制和命中测试时也会使用 [ImageConfiguration.textDirection] 字段。

### decoration

no setter
要绘制的装饰。

通常是一个 [BoxDecoration]。

### position

no setter
盒子装饰应绘制在子级后面还是前面。
