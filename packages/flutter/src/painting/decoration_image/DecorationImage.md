---
title: DecorationImage
slug: DecorationImage-class
---

用于盒子装饰的图像。

该图像通过 [paintImage] 绘制，此类上各字段的含义在 [paintImage] 中有更详细的说明。

## 构造函数

### new

```dart
const DecorationImage({
  required ImageProvider image,
  ImageErrorListener? onError,
  ColorFilter? colorFilter,
  BoxFit? fit,
  AlignmentGeometry alignment = Alignment.center,
  Rect? centerSlice,
  ImageRepeat repeat = ImageRepeat.noRepeat,
  bool matchTextDirection = false,
  double scale = 1.0,
  double opacity = 1.0,
  FilterQuality filterQuality = FilterQuality.medium,
  bool invertColors = false,
  bool isAntiAlias = false,
})
```

创建一个用于在 [BoxDecoration] 中显示的图像。

## 静态方法

### lerp

```dart
DecorationImage? lerp(
  DecorationImage? a,
  DecorationImage? b,
  double t,
)
```

在两个 [DecorationImage] 之间进行线性插值。

`t` 参数表示时间轴上的位置：0.0 表示插值尚未开始，返回 `a`；1.0 表示插值已完成，返回 `b`；介于两者之间的值表示插值处于 `a` 与 `this` 之间时间轴上的相应位置。插值可以外推超出 0.0 和 1.0 的范围，因此负值和大于 1.0 的值也是合法的（例如用 [Curves.elasticInOut] 等曲线很容易生成这类值）。

`t` 的取值通常来自 [Animation<double>]，例如 [AnimationController]。

## 实例属性

### alignment

如何在其边界内对齐图像。

对齐方式将图像内的给定位置对齐到布局边界内的给定位置。例如，[Alignment] 取值为 (-1.0, -1.0) 时，会将图像对齐到其布局边界的左上角；取值为 (1.0, 1.0) 时，会将图像的右下角对齐到其布局边界的右下角。类似地，取值为 (0.0, 1.0) 时，会将图像底边中点对齐到其布局边界底边的中点。

若要显示图像的某一部分，请考虑使用 [CustomPainter] 和 [Canvas.drawImageRect]。

若 [alignment] 依赖 [TextDirection]（即它是一个 [AlignmentDirectional]），则在绘制图像时必须提供可用的 [TextDirection]。

默认值为 [Alignment.center]。

另请参阅：

- [Alignment]，一个包含便捷常量的类，通常用于指定 [AlignmentGeometry]。
- [AlignmentDirectional]，与 [Alignment] 类似，但用于指定相对于文本方向的对齐方式。

### centerSlice

九宫格图像的中心切片区域。

中心切片区域内的图像部分将同时在水平和垂直方向拉伸，以适配目标区域；中心切片区域上方和下方的部分仅在水平方向拉伸；中心切片区域左侧和右侧的部分仅在垂直方向拉伸。

拉伸操作是为了使图像适配 [fit] 指定的盒子。当 [centerSlice] 非 null 时，[fit] 默认取值为 [BoxFit.fill]，它会使目标图像尺寸相对原始宽高比发生变形。若使用不会使目标图像尺寸发生变形的 [BoxFit] 取值，则 [centerSlice] 不会产生任何效果（因为图像的九个区域会以相同的缩放比例渲染，就如同未指定 [centerSlice] 一样）。

### colorFilter

绘制图像前应用于该图像的颜色滤镜。

### filterQuality

用于设置图像的 filterQuality。

默认值为 [FilterQuality.medium]。

### fit

图像应如何嵌入到盒子中。

若 [centerSlice] 为 null，默认值为 [BoxFit.scaleDown]；若 [centerSlice] 非 null，默认值为 [BoxFit.fill]。

更多详情参见 [paintImage] 处的讨论。

### image

要绘制到装饰中的图像。

通常这会是一个 [AssetImage]（用于随应用打包的图像）或一个 [NetworkImage]（用于从网络获取的图像）。

### invertColors

绘制时是否反转图像的颜色。

反转图像颜色会对画笔应用一个新的颜色滤镜。若已指定了其他颜色滤镜，反转操作会在其之后应用。此功能主要用于实现 iOS 上的智能反转。

另请参阅：

- [Paint.invertColors]，dart:ui 中的相应实现。

### isAntiAlias

绘制图像时是否使用抗锯齿。

抗锯齿可以缓解图像旋转时出现的锯齿状瑕疵。

### matchTextDirection

是否按 [TextDirection] 的方向绘制图像。

若为 true，则在 [TextDirection.ltr] 环境下，图像将以其原点位于左上角绘制（图像的"常规"绘制方向）；在 [TextDirection.rtl] 环境下，图像将在水平方向上以 -1 的缩放因子绘制，使其原点位于右上角。

### onError

加载 [image] 时发生错误的可选错误回调。

### opacity

若非 null，此值会在绘制到画布之前与每个图像像素的不透明度相乘。

这比使用 [Opacity] 或 [FadeTransition] 来改变图像不透明度更高效。

### repeat

如何绘制盒子中未被图像覆盖的部分。

### scale

定义每个逻辑像素应显示的图像像素数。

scale 的默认值为 1.0。图像的最终缩放比例由 [scale] 与给定 [ImageProvider] 的 scale 相乘计算得出。

## 实例方法

### createPainter

```dart
DecorationImagePainter createPainter(VoidCallback onChanged)
```

为此 [DecorationImage] 创建一个 [DecorationImagePainter]。

每当图像需要重新绘制时（例如因为它在增量加载，或因为它是动画），都会调用 `onChanged` 参数。
