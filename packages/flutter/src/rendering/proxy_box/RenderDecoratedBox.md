---
title: RenderDecoratedBox
slug: RenderDecoratedBox-class
---

在其子组件绘制之前或之后绘制一个 [Decoration]。

## 构造函数

### new

```dart
RenderDecoratedBox({
  required Decoration decoration,
  DecorationPosition position = DecorationPosition.background,
  ImageConfiguration configuration = ImageConfiguration.empty,
  RenderBox? child,
})
```

创建一个装饰盒。

[decoration]、[position] 和 [configuration] 参数不能为 null。默认情况下，装饰会绘制在子组件的后面。

[ImageConfiguration] 会被传递给该装饰（并填入尺寸信息），以便其解析图片。

## 实例属性

### configuration

无设置器
绘制时传递给该装饰的设置，使其能够正确解析图片。参见 [ImageProvider.resolve] 和 [BoxPainter.paint]。

对于依赖方向的 [Decoration]，绘制和命中测试时也会用到 [ImageConfiguration.textDirection] 字段。

### decoration

无设置器
要绘制的装饰。

通常是 [BoxDecoration]。

### position

无设置器
盒装饰应绘制在子组件的后面还是前面。
