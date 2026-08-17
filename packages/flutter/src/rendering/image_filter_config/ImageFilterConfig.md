---
title: ImageFilterConfig
slug: ImageFilterConfig-class
---

一种图像滤镜的描述，可以适配其目标的布局。

使用 [ImageFilterConfig] 定义依赖于组件或渲染对象的大小、位置或其他布局属性的视觉效果。

与作为引擎级对象、参数静态的 [ui.ImageFilter] 不同，[ImageFilterConfig] 充当框架级的蓝图。它会推迟实际滤镜的创建，直到绘制阶段才使用 [ImageFilterContext] 将其解析为 [ui.ImageFilter]。

这一解析过程使滤镜能够将布局信息用作参数。例如，滤镜可以使用上下文提供的 [Rect] 边界，将其采样区域限制在该对象的边界之内。

大多数与布局无关的滤镜可以使用默认构造函数进行包装。对于需要布局信息的效果（例如“有界”模糊），请使用专用构造函数。

另请参阅：

- [ImageFilterContext]，提供用于解析此配置的布局信息。
- [ImageFilterConfig.blur]，可用于创建将采样限制在对象边界内的“有界模糊”。
- [ui.ImageFilter]，此配置最终解析成的引擎级类。
- [BackdropFilter.filterConfig]，使用此类来配置其效果。

## 构造函数

### new

```dart
const ImageFilterConfig(ui.ImageFilter filter)
```

创建一个直接包装现有 [ui.ImageFilter] 的配置。

此构造函数可将标准的引擎级滤镜适配到需要 [ImageFilterConfig] 的 API 中。

由于提供的 [ui.ImageFilter] 已经实例化，解析时无法再纳入来自 [ImageFilterContext] 的布局信息（例如边界）。例如，包装一个 [ui.ImageFilter.blur] 会得到一个参数固定的静态模糊效果。

对于必须适配布局的效果（例如“有界”模糊），请改用 [ImageFilterConfig.blur] 构造函数。

使用此构造函数创建的实例的 [filter] 属性会返回原始滤镜。

### _

```dart
const ImageFilterConfig._()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

### blur

```dart
const ImageFilterConfig.blur({
  double sigmaX,
  double sigmaY,
  ui.TileMode tileMode,
  bool bounded,
})
```

创建一个高斯模糊的配置。

`sigmaX` 和 `sigmaY` 参数分别是高斯核在 x 和 y 方向上的标准差。

`tileMode` 参数决定模糊应如何处理边缘。

`bounded` 参数（默认为 false）控制采样策略：

- 如果为 false，滤镜会使用标准采样方式应用于整个画布。
- 如果为 true，滤镜会执行“有界模糊”，通常用于复现 iOS 上高保真的毛玻璃效果。

在“有界模糊”模式下，卷积核仅从该对象的边界矩形内进行采样。边界之外的像素被视为透明，结果会被归一化以在边缘处保持完全不透明。此模式可防止相邻内容的颜色渗透。

与底层 API [ui.ImageFilter.blur] 不同，此构造函数不需要显式指定 [Rect]。由于 [ImageFilterConfig] 是在绘制阶段解析的，它会自动使用 [ImageFilterContext] 提供的 [Rect] 边界。这确保了该效果始终与布局保持完全同步，无需手动管理坐标。

此模式只会限制模糊的采样来源，不会裁剪输出内容。因此几乎总应搭配一个裁剪组件（例如 [ClipRect]）使用，以避免在对象边界之外看到模糊的伪影。

### compose

```dart
const ImageFilterConfig.compose({
  required ImageFilterConfig outer,
  required ImageFilterConfig inner,
})
```

将 `inner` 滤镜配置与 `outer` 组合，以合并二者的效果。

创建一个单一的 [ImageFilterConfig]，应用它时的效果与依次应用 `inner` 和 `outer` 相同，即 result = outer(inner(source))。

## 实例属性

### debugShortDescription

无 setter
当此滤镜是使用 [ImageFilterConfig.compose] 创建的复合 [ImageFilterConfig] 的一部分时，用于显示的描述文本。

### filter

无 setter
如果此配置是通过包装现有滤镜创建的，则为底层的 [ui.ImageFilter]。

只有当此对象是使用默认的 [ImageFilterConfig.new] 构造函数创建时，此获取器才会返回非 null 值。

对于所有其他构造函数（例如 [ImageFilterConfig.blur]），此获取器会返回 null，即使该滤镜的参数当前并不依赖布局信息也是如此。对于这些配置，必须使用 [resolve] 来获取实际的 [ui.ImageFilter]。

## 实例方法

### resolve

```dart
ui.ImageFilter resolve(ImageFilterContext context)
```

在应用滤镜的组件的给定上下文中，将此配置解析为一个 [ui.ImageFilter]。
