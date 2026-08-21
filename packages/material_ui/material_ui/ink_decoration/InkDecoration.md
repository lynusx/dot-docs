---
title: InkDecoration
slug: InkDecoration-class
---

[Material] 上某一部分的装饰。

此对象很少直接创建。与其直接创建一个 ink decoration，不如考虑使用 [Ink] 组件，它结合 [Padding] 和 [ConstrainedBox] 使用此类，在 [Material] 上绘制装饰。

另请参阅：

- [Ink]，与之对应的组件。
- [InkResponse]，它使用手势在父级 [Material] 中触发墨迹高亮和墨迹波纹。
- [InkWell]，一种矩形的 [InkResponse]（最常见的墨迹响应类型）。
- [Material]，墨迹绘制于其上的组件。

## 构造函数

### new

```dart
InkDecoration({
  required Decoration? decoration,
  bool isVisible = true,
  required ImageConfiguration _configuration,
  required MaterialInkController controller,
  required RenderBox referenceBox,
  VoidCallback? onRemoved,
})
```

在 [Material] 上绘制一个装饰。

## 实例属性

### configuration

无设置器
绘制时传给从 [decoration] 获取的 [BoxPainter] 的配置。

[ImageConfiguration.size] 字段会被忽略（在绘制时会被替换为 [referenceBox] 的尺寸）。

### decoration

无设置器
要在 [Material] 上绘制的内容。

该装饰会以 [referenceBox] 的位置和尺寸，绘制在拥有 [controller] 的 [Material] 上。

### isVisible

无设置器
是否应绘制该装饰。

默认值为 true。
