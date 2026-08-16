---
title: FadeInImage
slug: FadeInImage-class
---

在目标 [image] 加载期间显示一张 [placeholder] 占位图，加载完成后再淡入新图像的组件。

可以使用此类来显示加载耗时较长的图像（例如 [NetworkImage.new]），使图像以优雅的动画效果出现在屏幕上，而不是突兀地弹出。

{@youtube 560 315 https://www.youtube.com/watch?v=pK738Pg9cxc}

如果 [image] 同步发出了一个 [ImageInfo]（例如图像已被加载并缓存的情况），则会立即显示 [image]，而 [placeholder] 永远不会显示。

[fadeOutDuration] 和 [fadeOutCurve] 属性用于控制 [placeholder] 的淡出动画。

[fadeInDuration] 和 [fadeInCurve] 属性用于控制目标 [image] 的淡入动画。

建议使用已经缓存的 [placeholder]，这样它可以立即显示出来，从而避免图像突兀地弹出到屏幕上。

当 [image] 发生变化时，它会被解析为一个新的 [ImageStream]。如果新的 [ImageStream.key] 不同，此组件会订阅新的流，并用新流发出的图像替换当前显示的图像。

当 [placeholder] 发生变化且 [image] 尚未发出 [ImageInfo] 时，[placeholder] 会被解析为一个新的 [ImageStream]。如果新的 [ImageStream.key] 不同，此组件会订阅新的流，并用新流发出的图像替换当前显示的图像。

当 [placeholder] 或 [image] 任一发生变化时，此组件会继续显示之前已加载的图像（如果有），直到新的图像提供者提供不同的图像为止。这被称为"无缝播放"（gapless playback，另请参阅 [Image.gaplessPlayback]）。

{@tool snippet}

```dart
FadeInImage(
  // here `bytes` is a Uint8List containing the bytes for the in-memory image
  placeholder: MemoryImage(bytes),
  image: const NetworkImage('https://backend.example.com/image.png'),
)
```

{@end-tool}

## 构造函数

### new

```dart
const FadeInImage({
  Key? key,
  required ImageProvider placeholder,
  ImageErrorWidgetBuilder? placeholderErrorBuilder,
  required ImageProvider image,
  ImageErrorWidgetBuilder? imageErrorBuilder,
  bool excludeFromSemantics = false,
  String? imageSemanticLabel,
  Duration fadeOutDuration = const Duration(milliseconds: 300),
  Curve fadeOutCurve = Curves.easeOut,
  Duration fadeInDuration = const Duration(milliseconds: 700),
  Curve fadeInCurve = Curves.easeIn,
  Color? color,
  BlendMode? colorBlendMode,
  Color? placeholderColor,
  BlendMode? placeholderColorBlendMode,
  double? width,
  double? height,
  BoxFit? fit,
  BoxFit? placeholderFit,
  FilterQuality filterQuality = FilterQuality.medium,
  FilterQuality? placeholderFilterQuality,
  AlignmentGeometry alignment = Alignment.center,
  ImageRepeat repeat = ImageRepeat.noRepeat,
  bool matchTextDirection = false,
})
```

创建一个在 [image] 加载期间显示 [placeholder] 的组件，加载完成后将占位图淡出并将图像淡入。

[placeholder] 和 [image] 都可以被包装进 [ResizeImage] 中，以提供自定义的解码/缓存尺寸。

[placeholder] 和 [image] 可以通过 [fit] 和 [placeholderFit] 分别设置各自的 BoxFit。

[placeholder] 和 [image] 可以通过 [filterQuality] 和 [placeholderFilterQuality] 分别设置各自的 FilterQuality。

如果 [excludeFromSemantics] 为 true，则 [imageSemanticLabel] 将被忽略。

### assetNetwork

```dart
FadeInImage.assetNetwork({
  Key? key,
  required String placeholder,
  ImageErrorWidgetBuilder? placeholderErrorBuilder,
  required String image,
  ImageErrorWidgetBuilder? imageErrorBuilder,
  AssetBundle? bundle,
  double? placeholderScale,
  double imageScale = 1.0,
  bool excludeFromSemantics = false,
  String? imageSemanticLabel,
  Duration fadeOutDuration = const Duration(milliseconds: 300),
  Curve fadeOutCurve = Curves.easeOut,
  Duration fadeInDuration = const Duration(milliseconds: 700),
  Curve fadeInCurve = Curves.easeIn,
  double? width,
  double? height,
  BoxFit? fit,
  Color? color,
  BlendMode? colorBlendMode,
  Color? placeholderColor,
  BlendMode? placeholderColorBlendMode,
  BoxFit? placeholderFit,
  FilterQuality filterQuality = FilterQuality.medium,
  FilterQuality? placeholderFilterQuality,
  AlignmentGeometry alignment = Alignment.center,
  ImageRepeat repeat = ImageRepeat.noRepeat,
  bool matchTextDirection = false,
  int? placeholderCacheWidth,
  int? placeholderCacheHeight,
  int? imageCacheWidth,
  int? imageCacheHeight,
})
```

创建一个组件，在从网络加载最终图像的同时，使用存储在 asset bundle 中的占位图像。

`placeholder` 参数是该图像在 asset bundle 中的 key。

`image` 参数是最终图像的 URL。

`placeholderScale` 和 `imageScale` 参数会分别传递给对应的 [ImageProvider]（另请参阅 [ImageInfo.scale]）。

如果省略 `placeholderScale` 或其值为 null，则会尝试对 [placeholder] 图像进行像素密度感知的资源解析；否则将使用指定的确切资源。

如果提供了 [placeholderCacheWidth]、[placeholderCacheHeight]、[imageCacheWidth] 或 [imageCacheHeight]，会告知引擎应以指定尺寸对相应图像进行解码。无论这些参数如何设置，图像最终都会按布局的约束或 [width] 和 [height] 进行渲染。这些参数的主要目的是降低 [ImageCache] 的内存占用。

另请参阅：

- [Image.asset]，其中包含关于从 asset bundle 加载图像的更多细节。
- [Image.network]，其中包含关于从网络加载图像的更多细节。

### memoryNetwork

```dart
FadeInImage.memoryNetwork({
  Key? key,
  required Uint8List placeholder,
  ImageErrorWidgetBuilder? placeholderErrorBuilder,
  required String image,
  ImageErrorWidgetBuilder? imageErrorBuilder,
  double placeholderScale = 1.0,
  double imageScale = 1.0,
  bool excludeFromSemantics = false,
  String? imageSemanticLabel,
  Duration fadeOutDuration = const Duration(milliseconds: 300),
  Curve fadeOutCurve = Curves.easeOut,
  Duration fadeInDuration = const Duration(milliseconds: 700),
  Curve fadeInCurve = Curves.easeIn,
  double? width,
  double? height,
  BoxFit? fit,
  Color? color,
  BlendMode? colorBlendMode,
  Color? placeholderColor,
  BlendMode? placeholderColorBlendMode,
  BoxFit? placeholderFit,
  FilterQuality filterQuality = FilterQuality.medium,
  FilterQuality? placeholderFilterQuality,
  AlignmentGeometry alignment = Alignment.center,
  ImageRepeat repeat = ImageRepeat.noRepeat,
  bool matchTextDirection = false,
  int? placeholderCacheWidth,
  int? placeholderCacheHeight,
  int? imageCacheWidth,
  int? imageCacheHeight,
})
```

创建一个组件，在从网络加载最终图像的同时，使用存储在内存中的占位图像。

`placeholder` 参数包含该内存中图像的字节数据。

`image` 参数是最终图像的 URL。

`placeholderScale` 和 `imageScale` 参数会分别传递给对应的 [ImageProvider]（另请参阅 [ImageInfo.scale]）。

如果提供了 [placeholderCacheWidth]、[placeholderCacheHeight]、[imageCacheWidth] 或 [imageCacheHeight]，会告知引擎应以指定尺寸对相应图像进行解码。无论这些参数如何设置，图像最终都会按布局的约束或 [width] 和 [height] 进行渲染。这些参数的主要目的是降低 [ImageCache] 的内存占用。

[placeholder]、[image]、[placeholderScale]、[imageScale]、[fadeOutDuration]、[fadeOutCurve]、[fadeInDuration]、[fadeInCurve]、[alignment]、[repeat] 和 [matchTextDirection] 这些参数都不能为 null。

另请参阅：

- [Image.memory]，其中包含关于从内存加载图像的更多细节。
- [Image.network]，其中包含关于从网络加载图像的更多细节。

## 实例属性

### alignment

如何在其边界内对齐图像。

对齐方式将图像中的给定位置与布局边界中的给定位置对齐。例如，[Alignment] 值为 (-1.0, -1.0) 会将图像对齐到其布局边界的左上角，而 [Alignment] 值为 (1.0, 1.0) 会将图像的右下角与其布局边界的右下角对齐。类似地，值为 (0.0, 1.0) 会将图像底部中点与其布局边界底边的中点对齐。

如果 [alignment] 依赖于 [TextDirection]（即它是一个 [AlignmentDirectional]），则作用域内必须存在一个环境 [Directionality] 组件。

默认值为 [Alignment.center]。

另请参阅：

- [Alignment]，一个提供便捷常量的类，通常用于指定 [AlignmentGeometry]。
- [AlignmentDirectional]，与 [Alignment] 类似，但用于指定相对于文本方向的对齐方式。

### color

如果非 null，此颜色会通过 [colorBlendMode] 与每个图像像素混合。

该颜色作用于 [image]。

另请参阅：

- [placeholderColor]，作用于 [placeholder] 的颜色。

### colorBlendMode

用于将 [color] 与此 [image] 进行组合。

默认值为 [BlendMode.srcIn]。就混合模式而言，[color] 是源（source），此图像是目标（destination）。

另请参阅：

- [BlendMode]，其中包含各混合模式效果的图示。
- [placeholderColorBlendMode]，作用于 [placeholder] 的颜色混合模式。

### excludeFromSemantics

是否将此图像排除在语义（semantics）之外。

这对于不向应用传达有意义信息的图像很有用。

### fadeInCurve

[image] 淡入动画所使用的曲线。

### fadeInDuration

[image] 淡入动画的持续时间。

### fadeOutCurve

[placeholder] 淡出动画所使用的曲线。

### fadeOutDuration

[placeholder] 淡出动画的持续时间。

### filterQuality

图像的渲染质量。

{@macro flutter.widgets.image.filterQuality}

### fit

如何将图像嵌入布局过程中分配的空间。

默认值取决于其他字段的设置，具体参见 [paintImage] 处的讨论。

### height

如果非 null，则要求图像具有此高度。

如果为 null，图像会选择一个能最好地保持其固有宽高比的尺寸。如果占位图像的尺寸与目标图像不一致，这可能导致画面突然变化。该尺寸还会受到缩放因子的影响。

### image

加载完成后所显示的目标图像。

### imageErrorBuilder

在图像加载过程中发生错误时调用的构建函数。

如果未提供此构建函数，任何异常都会上报给 [FlutterError.onError]。如果提供了此函数，调用方应通过提供替代组件来处理该异常，或者重新抛出该异常。

### imageSemanticLabel

[image] 的语义描述。

用于向 Android 上的 TalkBack 和 iOS 上的 VoiceOver 提供关于 [image] 的描述。

该描述在显示 [placeholder] 期间以及图像加载完成后均会使用。

### matchTextDirection

是否按照 [TextDirection] 的方向绘制图像。

如果此值为 true，那么在 [TextDirection.ltr] 环境下，图像会以其原点位于左上角的方式绘制（图像的"常规"绘制方向）；而在 [TextDirection.rtl] 环境下，图像会在水平方向上以 -1 的缩放因子绘制，使原点位于右上角。

这种设置有时用于为从左到右语言环境设计的图像在从右到左的环境中显示。使用此选项时要小心，不要翻转带有固有阴影、文字或其他在翻转后会显得不正确的效果的图像。

如果此值为 true，作用域内必须存在一个环境 [Directionality] 组件。

### placeholder

在目标 [image] 加载期间显示的图像。

### placeholderColor

如果非 null，此颜色会通过 [placeholderColorBlendMode] 与每个占位图像像素混合。

该颜色作用于 [placeholder]。

另请参阅：

- [color]，作用于 [image] 的颜色。

### placeholderColorBlendMode

用于将 [placeholderColor] 与 [placeholder] 图像进行组合。

默认值为 [BlendMode.srcIn]。就混合模式而言，[placeholderColor] 是源（source），此占位图像是目标（destination）。

另请参阅：

- [BlendMode]，其中包含各混合模式效果的图示。
- [colorBlendMode]，作用于 [image] 的颜色混合模式。

### placeholderErrorBuilder

在占位图像加载过程中发生错误时调用的构建函数。

如果未提供此构建函数，任何异常都会上报给 [FlutterError.onError]。如果提供了此函数，调用方应通过提供替代组件来处理该异常，或者重新抛出该异常。

### placeholderFilterQuality

占位图像的渲染质量。

{@macro flutter.widgets.image.filterQuality}

### placeholderFit

如何将占位图像嵌入布局过程中分配的空间。

如果未设置值，将回退使用 [fit]。

### repeat

如何绘制布局边界内未被图像覆盖的部分。

### width

如果非 null，则要求图像具有此宽度。

如果为 null，图像会选择一个能最好地保持其固有宽高比的尺寸。如果占位图像的尺寸与目标图像不一致，这可能导致画面突然变化。该尺寸还会受到缩放因子的影响。
