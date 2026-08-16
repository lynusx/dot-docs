---
title: PaintingBinding
slug: PaintingBinding-mixin
---

绘制库的绑定。

挂钩到缓存淘汰逻辑中，用于清空图像缓存。

要求提前混入 [ServicesBinding]。

## 静态属性

### instance

no setter
当前的 [PaintingBinding]（如果已创建）。

提供对此混入类所暴露功能的访问。使用此 getter 前必须先初始化该绑定；通常通过调用 [runApp] 或 [WidgetsFlutterBinding.ensureInitialized] 来完成。

### shaderWarmUp

在 [initInstances] 期间要执行的 [ShaderWarmUp] 实例。

默认值为 `null`，表示不执行着色器预热。部分平台可能在至少显示一帧之前不支持着色器预热。

如果应用中存在需要编译复杂着色器的场景，可能会在动画或交互过程中出现卡顿。在这种情况下，可以在创建绑定之前（对普通 Flutter 应用通常在 [runApp] 之前，对 Flutter driver 测试则在 [enableFlutterDriverExtension] 之前）将 [shaderWarmUp] 设为自定义的 [ShaderWarmUp]，如果该对象在其 [ShaderWarmUp.warmUpOnCanvas] 方法中绘制了这个复杂场景，这样做会有所帮助，因为这样可以让 Flutter 在启动期间预先编译并缓存所需的着色器。

目前，预热是在光栅线程上同步进行的，这意味着第一帧在光栅线程上的渲染会被推迟，直到预热完成。

预热只有在安装后或清除数据后的首次运行时才会产生较大开销（100ms～200ms，具体取决于要编译的着色器）。预热不会阻塞平台线程，因此不会出现"应用无响应"警告。

如果此值为 null，则不执行着色器预热。

另请参阅：

- [ShaderWarmUp]，用于实现自定义预热场景的接口。
- <https://docs.flutter.dev/perf/shader>

## 实例属性

### imageCache

no setter
实现 Flutter 框架图像缓存的单例。

该缓存由 [ImageProvider] 在内部使用，通常不应直接访问。

图像缓存在启动期间由 [createImageCache] 方法创建。

### systemFonts

no setter
一个可监听对象，在系统上可用字体发生变化时发出通知。

系统安装或移除新字体时，系统字体可能会发生变化。要正确反映这一变化，此时需要对文本相关组件重新布局。

显示文本和/或测量文本的对象（例如通过 [TextPainter] 或 [Paragraph]）应监听此对象，并在其变化时重绘/重新测量。

## 实例方法

### createImageCache

```dart
ImageCache createImageCache()
```

创建 [ImageCache] 单例（可通过 [imageCache] 访问）。

此方法可以被重写以提供自定义的图像缓存。

### instantiateImageCodecFromBuffer

```dart
Future<ui.Codec> instantiateImageCodecFromBuffer(
  ui.ImmutableBuffer buffer, {
  int? cacheWidth,
  int? cacheHeight,
  bool allowUpscaling = false,
})
```

调用 [ImageCache] 中的 [dart:ui.instantiateImageCodecFromBuffer]。

[buffer] 参数应为一个 [ui.ImmutableBuffer] 实例，可以通过 [ui.ImmutableBuffer.fromUint8List] 或 [ui.ImmutableBuffer.fromAsset] 获取。

[cacheWidth] 和 [cacheHeight] 参数在指定时，表示要将图像解码到的尺寸。

[cacheWidth] 和 [cacheHeight] 必须为大于等于 1 的正值，或为 null。可以只指定 `cacheWidth` 和 [cacheHeight] 中的一个，另一个保留为 null，此时省略的维度会按原始尺寸的宽高比进行缩放。如果两者都为 null 或省略，图像会按其原生分辨率解码。

[allowUpscaling] 参数决定了 `cacheWidth` 或 [cacheHeight] 参数是否会被限制在原始图像的固有宽度和高度以内。默认情况下，这两个维度会被限制，以避免图像占用不必要的内存。希望以超过原生分辨率显示图像的调用方，应优先考虑缩放绘制该图像的画布。

### instantiateImageCodecWithSize

```dart
Future<ui.Codec> instantiateImageCodecWithSize(
  ui.ImmutableBuffer buffer, {
  ui.TargetImageSizeCallback? getTargetSize,
})
```

调用 [ImageCache] 中的 [dart:ui.instantiateImageCodecWithSize]。

[buffer] 参数应为一个 [ui.ImmutableBuffer] 实例，可以通过 [ui.ImmutableBuffer.fromUint8List] 或 [ui.ImmutableBuffer.fromAsset] 获取。

[getTargetSize] 参数在指定时会被调用，并传入图像的固有尺寸，以确定要将图像解码到的尺寸。它返回的尺寸的宽度和高度必须为大于等于 1 的正值，或为 null。可以返回一个只指定 `width` 和 `height` 中一个的 [TargetImageSize]，另一个保留为 null，此时省略的维度会按原始尺寸的宽高比进行缩放。如果两者都为 null 或省略（在省略 [getTargetSize] 参数时同样如此），图像会按其原生分辨率解码。
