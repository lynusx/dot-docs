---
title: RenderBackdropFilter
slug: RenderBackdropFilter-class
---

对现有已绘制内容应用一个滤镜，然后绘制 [child]。

这个效果开销相对较大，尤其是当滤镜是非局部性的（例如模糊）时。

## 构造函数

### new

```dart
RenderBackdropFilter({
  RenderBox? child,
  ui.ImageFilter? filter,
  ImageFilterConfig? filterConfig,
  BlendMode blendMode = BlendMode.srcOver,
  bool enabled = true,
  BackdropKey? backdropKey,
})
```

创建一个背景滤镜。

必须提供 [filter] 或 [filterConfig] 二者之一，且仅能提供其中一个。两者都提供或都不提供都会导致断言错误。

[blendMode] 参数默认为 [BlendMode.srcOver]。

## 实例属性

### backdropKey

no setter
标识此滤镜将从中读取内容的 [BackdropGroup] 的背景键。

背景键的默认值为 `null`。

### blendMode

no setter
将经过滤镜处理的背景内容应用到背景表面时使用的混合模式。

{@macro flutter.widgets.BackdropFilter.blendMode}

### enabled

no setter
是否会对子级应用背景滤镜操作。

### filter

no setter
应用于现有已绘制内容的图像滤镜。

例如，可以考虑使用 [ui.ImageFilter.blur] 创建背景模糊效果。

[filter] 属性（借助 [ImageFilterConfig.new] 构造函数）与 [filterConfig] 等价，区别仅在于仅 [ImageFilterConfig] 支持的功能（例如 [ImageFilterConfig.blur] 中的 `bounds` 参数）。

通过此设置器赋值滤镜会覆盖任何已有的 [filterConfig]。

只有当滤镜是通过 [filter] 设置器赋值时，才应调用此获取器，否则会抛出断言错误。

### filterConfig

no setter
应用于现有已绘制内容的图像滤镜配置。

例如，可以考虑使用 [ImageFilterConfig.blur] 创建背景模糊效果。

[filterConfig] 属性（借助 [ImageFilterConfig.new] 构造函数）与 [filter] 等价，区别仅在于仅 [ImageFilterConfig] 支持的功能（例如 [ImageFilterConfig.blur] 中的 `bounds` 参数）。

赋值一个新的 [filterConfig] 会覆盖任何通过 [filter] 设置器赋值的现有滤镜。
