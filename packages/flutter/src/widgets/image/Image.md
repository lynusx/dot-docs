---
title: Image
slug: Image-class
---

一个用于显示图像的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=7oIAs-0G4mw}

Image 提供了多个构造函数，用于以不同方式指定图像：

- [Image.new]，从 [ImageProvider] 获取图像。
- [Image.asset]，通过 key 从 [AssetBundle] 获取图像。
- [Image.network]，从 URL 获取图像。
- [Image.file]，从 [File] 获取图像。
- [Image.memory]，从 [Uint8List] 获取图像。

支持以下图像格式：{@macro dart.ui.imageFormats}

若要自动进行与像素密度相关的资源解析，请使用 [AssetImage] 指定图像，并确保在组件树中 [Image] 组件之上存在 [MaterialApp]、[WidgetsApp] 或 [MediaQuery] 组件。

图像通过 [paintImage] 绘制，该方法详细说明了此类中各字段的含义。

{@tool snippet}
默认构造函数可搭配任意 [ImageProvider]（例如 [NetworkImage]）使用，用于显示来自互联网的图像。

![An image of an owl displayed by the image widget](https://flutter.github.io/assets-for-api-docs/assets/widgets/owl.jpg)

```dart
const Image(
  image: NetworkImage('https://flutter.github.io/assets-for-api-docs/assets/widgets/owl.jpg'),
)
```

{@end-tool}

{@tool snippet}
为方便起见，[Image] 组件还提供了多个构造函数来显示不同类型的图像。本示例使用 [Image.network] 构造函数显示来自互联网的图像。

![An image of an owl displayed by the image widget using the shortcut constructor](https://flutter.github.io/assets-for-api-docs/assets/widgets/owl-2.jpg)

```dart
Image.network('https://flutter.github.io/assets-for-api-docs/assets/widgets/owl-2.jpg')
```

{@end-tool}

多帧图像（例如动图 GIF）在 [TickerMode] 被禁用时会像其他动画一样暂停。当动画通过 [MediaQueryData.disableAnimations]（例如出于无障碍访问的目的）被禁用时，它们同样会暂停。如果图像首次加载时动画就处于暂停状态，将只显示第一帧，然后动画停止。

{@tool snippet}
/ 使用 [TickerMode] 暂停多帧图像的示例。

```dart
TickerMode(
  enabled: !isPaused,
  child: Image(image: myAnimatedGif),
),
```

{@end-tool}

## 内存占用

图像在内存中以未压缩的形式存储（以便渲染）。较大的图像会占用大量内存：一张 4K 图像（3840×2160）在假设每像素 32 位的情况下，会占用超过 30MB 的内存。

由于图像会被缓存到 [ImageCache] 中，这一问题会进一步加剧，因此大图像占用内存的时间可能比它们实际显示的时间还要长。

[Image.asset]、[Image.network]、[Image.file] 和 [Image.memory] 构造函数允许通过 `cacheWidth` 和 `cacheHeight` 参数指定自定义的解码尺寸。引擎随后会以指定的尺寸对图像进行解码和存储，而不是使用图像的原始尺寸。

这可以显著降低内存占用。例如，一张 4K 图像如果只会以 384×216 像素渲染（横向和纵向都是原尺寸的十分之一），在使用 `cacheWidth` 和 `cacheHeight` 参数指定这些尺寸后，仅占用 330KB 内存，内存占用降低了 100 倍。

## 自定义图像提供者

{@tool sample}
本示例创建了一个 [NetworkImage] 的变体，它会通过图像 URL 中的查询参数，把所有 [ImageConfiguration] 信息（区域设置、平台、尺寸等）传递给服务器。

** See code in examples/api/lib/painting/image_provider/image_provider.0.dart **
{@end-tool}

另请参阅：

- [Icon]，用于显示来自字体的图像。
- [Ink.image]，在 Material 应用中显示图像的首选方式（尤其是当图像位于 [Material] 且其上方会有 [InkWell] 时）。
- [Image](dart-ui/Image-class.html)，[dart:ui] 库中的类。
- Cookbook：[Display images from the internet](https://docs.flutter.dev/cookbook/images/network-image)
- Cookbook：[Fade in images with a placeholder](https://docs.flutter.dev/cookbook/images/fading-in-images)

## 构造函数

### new

```dart
const Image({
  Key? key,
  required ImageProvider image,
  ImageFrameBuilder? frameBuilder,
  ImageLoadingBuilder? loadingBuilder,
  ImageErrorWidgetBuilder? errorBuilder,
  String? semanticLabel,
  bool excludeFromSemantics = false,
  double? width,
  double? height,
  Color? color,
  Animation<double>? opacity,
  BlendMode? colorBlendMode,
  BoxFit? fit,
  AlignmentGeometry alignment = Alignment.center,
  ImageRepeat repeat = ImageRepeat.noRepeat,
  Rect? centerSlice,
  bool matchTextDirection = false,
  bool gaplessPlayback = false,
  bool isAntiAlias = false,
  FilterQuality filterQuality = FilterQuality.medium,
})
```

创建一个用于显示图像的组件。

若要显示来自网络或资源包的图像，可考虑分别使用 [Image.network] 和 [Image.asset]。

应指定 [width] 和 [height] 参数，或者将该组件置于会设置紧约束布局的上下文中。否则，图像的尺寸会在加载过程中发生变化，从而导致难看的布局跳动。

{@template flutter.widgets.image.filterQualityParameter}
使用 [filterQuality] 指定图像的渲染质量。
{@endtemplate}

如果 [excludeFromSemantics] 为 true，则 [semanticLabel] 会被忽略。

### asset

```dart
Image.asset(
  String name, {
  Key? key,
  AssetBundle? bundle,
  ImageFrameBuilder? frameBuilder,
  ImageErrorWidgetBuilder? errorBuilder,
  String? semanticLabel,
  bool excludeFromSemantics = false,
  double? scale,
  double? width,
  double? height,
  Color? color,
  Animation<double>? opacity,
  BlendMode? colorBlendMode,
  BoxFit? fit,
  AlignmentGeometry alignment = Alignment.center,
  ImageRepeat repeat = ImageRepeat.noRepeat,
  Rect? centerSlice,
  bool matchTextDirection = false,
  bool gaplessPlayback = false,
  bool isAntiAlias = false,
  String? package,
  FilterQuality filterQuality = FilterQuality.medium,
  int? cacheWidth,
  int? cacheHeight,
})
```

创建一个用于显示从资源包获取的 [ImageStream] 的组件。图像的 key 由 `name` 参数指定。

在显示来自 package 的图像时，`package` 参数必须非空，否则应为 null。详情请参阅 `Assets in packages` 一节。

如果省略 `bundle` 参数或其为 null，则使用 [DefaultAssetBundle]。

`scale` 参数指定按图像预期尺寸绘制时使用的线性缩放因子，同时作用于宽度和高度。
{@macro flutter.painting.imageInfo.scale}

默认情况下会尝试进行与像素密度相关的资源解析。此外：

- 如果提供了非空的 `scale` 参数，则会使用指定的确切资源。若要显示特定密度的图像变体，必须提供确切的路径（例如 `images/2x/cat.png`）。

如果 [excludeFromSemantics] 为 true，则 [semanticLabel] 会被忽略。

如果提供了 `cacheWidth` 或 `cacheHeight`，会告知引擎必须以指定尺寸解码图像。无论这些参数如何设置，图像仍会按布局约束或 [width]、[height] 进行渲染。这些参数主要用于降低 [ImageCache] 的内存占用。

应指定 [width] 和 [height] 参数，或者将该组件置于会设置紧约束布局的上下文中。否则，图像的尺寸会在加载过程中发生变化，从而导致难看的布局跳动。

{@macro flutter.widgets.image.filterQualityParameter}

{@tool snippet}

假设项目的 `pubspec.yaml` 文件包含以下内容：

```yaml
flutter:
  assets:
    - images/cat.png
    - images/2x/cat.png
    - images/3.5x/cat.png
```

{@end-tool}

在设备像素比为 2.0 的屏幕上，以下组件会渲染 `images/2x/cat.png` 文件：

```dart
Image.asset('images/cat.png')
```

该文件对应于项目 `images/2x/` 目录下名为 `cat.png` 的文件（路径相对于 `pubspec.yaml` 文件）。

在设备像素比为 4.0 的设备上，将使用 `images/3.5x/cat.png` 资源。在设备像素比为 1.0 的设备上，将使用 `images/cat.png` 资源。

`images/cat.png` 图像可以在磁盘上省略（但仍必须出现在清单中）。如果被省略，那么在设备像素比为 1.0 的设备上，会改为使用 `images/2x/cat.png` 图像。

## 使用 package 中的资源

若要用 package 中的资源创建组件，必须提供 [package] 参数。例如，假设有一个名为 `my_icons` 的 package，其中包含 `icons/heart.png`。

{@tool snippet}
显示该图像的方式如下：

```dart
Image.asset('icons/heart.png', package: 'my_icons')
```

{@end-tool}

package 自身使用的资源同样应按上述方式，通过 [package] 参数来显示。

如果所需资源已在该 package 的 `pubspec.yaml` 中指定，它会随应用自动打包。特别地，package 自身使用的资源必须在其 `pubspec.yaml` 中指定。

package 也可以选择在其 'lib/' 文件夹中放置未在 `pubspec.yaml` 中指定的资源。此时，若要打包这些图像，应用必须指定要包含哪些资源。例如，名为 `fancy_backgrounds` 的 package 可能有：

lib/backgrounds/background1.png lib/backgrounds/background2.png lib/backgrounds/background3.png

若要包含第一张图像，应用的 `pubspec.yaml` 应在 assets 部分指定它：

```yaml
assets:
  - packages/fancy_backgrounds/backgrounds/background1.png
```

`lib/` 是隐含的，因此不应包含在资源路径中。

另请参阅：

- [AssetImage]，用于实现省略 scale 时的行为。
- [ExactAssetImage]，用于实现指定了 scale 时的行为。
- <https://docs.flutter.dev/ui/assets/assets-and-images>，Flutter 资源入门介绍。

### file

```dart
Image.file(
  File file, {
  Key? key,
  double scale = 1.0,
  ImageFrameBuilder? frameBuilder,
  ImageErrorWidgetBuilder? errorBuilder,
  String? semanticLabel,
  bool excludeFromSemantics = false,
  double? width,
  double? height,
  Color? color,
  Animation<double>? opacity,
  BlendMode? colorBlendMode,
  BoxFit? fit,
  AlignmentGeometry alignment = Alignment.center,
  ImageRepeat repeat = ImageRepeat.noRepeat,
  Rect? centerSlice,
  bool matchTextDirection = false,
  bool gaplessPlayback = false,
  bool isAntiAlias = false,
  FilterQuality filterQuality = FilterQuality.medium,
  int? cacheWidth,
  int? cacheHeight,
})
```

创建一个用于显示从 [File] 获取的 [ImageStream] 的组件。

`scale` 参数指定按图像预期尺寸绘制时使用的线性缩放因子，同时作用于宽度和高度。
{@macro flutter.painting.imageInfo.scale}

应指定 [width] 和 [height] 参数，或者将该组件置于会设置紧约束布局的上下文中。否则，图像的尺寸会在加载过程中发生变化，从而导致难看的布局跳动。

在 Android 上，这可能需要 `android.permission.READ_EXTERNAL_STORAGE` 权限。

{@macro flutter.widgets.image.filterQualityParameter}

如果 [excludeFromSemantics] 为 true，则 [semanticLabel] 会被忽略。

如果提供了 `cacheWidth` 或 `cacheHeight`，会告知引擎必须以指定尺寸解码图像。无论这些参数如何设置，图像仍会按布局约束或 [width]、[height] 进行渲染。这些参数主要用于降低 [ImageCache] 的内存占用。

从文件加载图像会在内存中创建该文件的一份副本，并保留在 [ImageCache] 中。系统不会监视底层文件的变化。如果文件确实发生了变化，应用应从 [ImageCache] 中清除对应条目。

另请参阅：

- [FileImage] provider，可方便地清除底层文件。

### memory

```dart
Image.memory(
  Uint8List bytes, {
  Key? key,
  double scale = 1.0,
  ImageFrameBuilder? frameBuilder,
  ImageErrorWidgetBuilder? errorBuilder,
  String? semanticLabel,
  bool excludeFromSemantics = false,
  double? width,
  double? height,
  Color? color,
  Animation<double>? opacity,
  BlendMode? colorBlendMode,
  BoxFit? fit,
  AlignmentGeometry alignment = Alignment.center,
  ImageRepeat repeat = ImageRepeat.noRepeat,
  Rect? centerSlice,
  bool matchTextDirection = false,
  bool gaplessPlayback = false,
  bool isAntiAlias = false,
  FilterQuality filterQuality = FilterQuality.medium,
  int? cacheWidth,
  int? cacheHeight,
})
```

创建一个用于显示从 [Uint8List] 获取的 [ImageStream] 的组件。

`bytes` 参数指定已编码的图像字节数据，可以是以下任一支持的图像格式：
{@macro dart.ui.imageFormats}

`scale` 参数指定按图像预期尺寸绘制时使用的线性缩放因子，同时作用于宽度和高度。
{@macro flutter.painting.imageInfo.scale}

此构造函数只接受压缩过的图像格式（例如 PNG）。未压缩的格式（如 [dart:ui.Image.toByteData] 的默认格式 rawRgba）会导致异常。

应指定 [width] 和 [height] 参数，或者将该组件置于会设置紧约束布局的上下文中。否则，图像的尺寸会在加载过程中发生变化，从而导致难看的布局跳动。

{@macro flutter.widgets.image.filterQualityParameter}

如果 [excludeFromSemantics] 为 true，则 [semanticLabel] 会被忽略。

如果提供了 `cacheWidth` 或 `cacheHeight`，会告知引擎必须以指定尺寸解码图像。无论这些参数如何设置，图像仍会按布局约束或 [width]、[height] 进行渲染。这些参数主要用于降低 [ImageCache] 的内存占用。

### network

```dart
Image.network(
  String src, {
  Key? key,
  double scale = 1.0,
  ImageFrameBuilder? frameBuilder,
  ImageLoadingBuilder? loadingBuilder,
  ImageErrorWidgetBuilder? errorBuilder,
  String? semanticLabel,
  bool excludeFromSemantics = false,
  double? width,
  double? height,
  Color? color,
  Animation<double>? opacity,
  BlendMode? colorBlendMode,
  BoxFit? fit,
  AlignmentGeometry alignment = Alignment.center,
  ImageRepeat repeat = ImageRepeat.noRepeat,
  Rect? centerSlice,
  bool matchTextDirection = false,
  bool gaplessPlayback = false,
  FilterQuality filterQuality = FilterQuality.medium,
  bool isAntiAlias = false,
  Map<String, String>? headers,
  int? cacheWidth,
  int? cacheHeight,
  WebHtmlElementStrategy webHtmlElementStrategy =
      WebHtmlElementStrategy.never,
})
```

创建一个用于显示从网络获取的 [ImageStream] 的组件。

应指定 [width] 和 [height] 参数，或者将该组件置于会设置紧约束布局的上下文中。否则，图像的尺寸会在加载过程中发生变化，从而导致难看的布局跳动。

`scale` 参数指定按图像预期尺寸绘制时使用的线性缩放因子，同时作用于宽度和高度。
{@macro flutter.painting.imageInfo.scale}

无论 HTTP 响应头如何，所有网络图像都会被缓存。

可选的 [headers] 参数可用于在图像请求中发送自定义 HTTP 请求头。

{@macro flutter.widgets.image.filterQualityParameter}

如果 [excludeFromSemantics] 为 true，则 [semanticLabel] 会被忽略。

如果提供了 `cacheWidth` 或 `cacheHeight`，会告知引擎应以指定尺寸解码图像。无论这些参数如何设置，图像仍会按布局约束或 [width]、[height] 进行渲染。这些参数主要用于降低 [ImageCache] 的内存占用。

在网络图像位于 Web 平台的情况下，[cacheWidth] 和 [cacheHeight] 参数会被忽略，因为 Web 引擎将图像解码委托给了浏览器，而浏览器不支持自定义解码尺寸。

### Web 上的同源策略

由于浏览器对跨域资源共享（CORS）的限制，Flutter 在 Web 平台上无法从托管应用所在源（域名、协议或端口）以外的其他源获取图像，除非图像托管源明确允许这样做。可以通过配置图像托管服务器来解决 CORS 错误。更多信息请参阅 Mozilla 关于[同源策略](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy)与 [CORS 错误](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS/Errors)的介绍。

如果无法配置托管服务器（例如图像托管在 CDN 上或来自任意 URL），应用可以将 [Image.network] 的 `webHtmlElementStrategy` 参数设置为在 HTML 元素中显示图像，从而绕过同源策略。

该 HTML 元素被置于一个平台视图中，因此存在以下缺点：

- 性能欠佳。
- 无法被截图组件捕获。
- `headers` 参数必须为空或为 null。
- 部分图像选项会被忽略，包括 [opacity]、[colorBlendMode]、[repeat]、滤镜以及模糊效果。

默认情况下，此功能是关闭的（[WebHtmlElementStrategy.never]）。

### Android 权限

从网络获取图像需要网络权限。请确保所有的 AndroidMainifest.xml 变体（尤其是 release 版本）都具有网络权限。更多信息请参阅 https://docs.flutter.dev/data-and-backend/networking 。

## 实例属性

### alignment

如何在图像的边界内对齐图像。

alignment 会把图像中的指定位置与布局边界中的指定位置对齐。例如，[Alignment] 取值为 (-1.0, -1.0) 时，会把图像对齐到其布局边界的左上角；取值为 (1.0, 1.0) 时，会把图像的右下角与布局边界的右下角对齐。类似地，取值为 (0.0, 1.0) 时，会把图像底边中点与布局边界底边的中点对齐。

若要显示图像的某一部分，可考虑使用 [CustomPainter] 与 [Canvas.drawImageRect]。

如果 [alignment] 依赖于 [TextDirection]（即它是 [AlignmentDirectional]），则作用域内必须存在一个环境 [Directionality] 组件。

默认为 [Alignment.center]。

另请参阅：

- [Alignment]，一个包含便捷常量的类，通常用于指定 [AlignmentGeometry]。
- [AlignmentDirectional]，与 [Alignment] 类似，用于指定相对于文本方向的对齐方式。

### centerSlice

九宫格图像的中心切片区域。

图像中位于中心切片区域内的部分，会同时在水平和垂直方向被拉伸以适配目标尺寸。中心切片区域上方与下方的图像部分只会在水平方向被拉伸，左侧与右侧的图像部分只会在垂直方向被拉伸。

### color

如果非空，该颜色会通过 [colorBlendMode] 与每个图像像素混合。

### colorBlendMode

用于将 [color] 与该图像组合。

默认值为 [BlendMode.srcIn]。就混合模式而言，[color] 是源（source），该图像是目标（destination）。

另请参阅：

- [BlendMode]，其中包含每种混合模式效果的示意说明。

### errorBuilder

图像加载过程中发生错误时调用的构建函数。

如果未提供此构建函数，任何异常都会被报告给 [FlutterError.onError]。如果提供了此构建函数，调用方应通过提供替代组件来处理异常，或重新抛出该异常。

{@tool dartpad}
以下示例使用 [errorBuilder] 在图像加载失败时显示 "Image failed to load"，并将错误打印到控制台。

** See code in examples/api/lib/widgets/image/image.error_builder.0.dart **
{@end-tool}

### excludeFromSemantics

是否将该图像排除在语义（semantics）之外。

对于不向应用传达有意义信息的图像很有用。

### filterQuality

图像的渲染质量。

{@template flutter.widgets.image.filterQuality}
如果图像本身质量较高，且其像素与物理屏幕像素完美对齐，可能不需要额外的质量增强。这种情况下，[FilterQuality.none] 是最高效的。

如果像素与屏幕像素没有完美对齐，或者图像本身质量较低，[FilterQuality.none] 可能会产生不理想的伪影。这种情况下，可考虑使用其他 [FilterQuality] 取值来提升渲染图像的质量。像素可能因为变换或缩放而与屏幕像素错位。

默认为 [FilterQuality.medium]。

另请参阅：

- [FilterQuality]，包含所有可选滤镜质量选项的枚举。
  {@endtemplate}

### fit

在布局过程中分配的空间内如何嵌入图像。

默认值取决于其他字段。详见 [paintImage] 中的说明。

### frameBuilder

负责创建代表该图像的组件的构建函数。

如果该值为 null，该组件会在第一帧图像可用时立即显示图像（如果图像是异步可用的，会显得像是突然“弹出”）。调用方可以使用此构建函数为图像添加效果（例如图像可用时的淡入效果），或在图像加载期间显示占位组件。

有关如何解读传递给该构建函数的参数的更多信息，请参阅 [ImageFrameBuilder] 的文档。

若要更精细地控制图像加载进度向用户传达的方式，请参阅 [loadingBuilder]。

## 与 [loadingBuilder] 的串联

如果一张图像还_同时_指定了 [loadingBuilder]，两个构建函数会被串联起来：本构建函数的_结果_会作为 `child` 参数传递给 [loadingBuilder]。例如，考虑以下两个构建函数联合使用的情况：

{@template flutter.widgets.Image.frameBuilder.chainedBuildersExample}

```dart
Image(
  image: _image,
  frameBuilder: (BuildContext context, Widget child, int? frame, bool? wasSynchronouslyLoaded) {
    return Padding(
      padding: const EdgeInsets.all(8.0),
      child: child,
    );
  },
  loadingBuilder: (BuildContext context, Widget child, ImageChunkEvent? loadingProgress) {
    return Center(child: child);
  },
)
```

在这个例子中，组件层级结构将包含以下内容：

```dart
Center(
  child: Padding(
    padding: const EdgeInsets.all(8.0),
    child: image,
  ),
),
```

{@endtemplate}

{@tool dartpad}
以下示例演示了如何使用此构建函数，实现一张加载完成后淡入的图像。

本示例包含的功能，只是 [FadeInImage] 组件开箱即用所提供功能的一个有限子集。

** See code in examples/api/lib/widgets/image/image.frame_builder.0.dart **
{@end-tool}

### gaplessPlayback

当图像的 image provider 发生变化时，是继续显示旧图像（true），还是短暂显示空白（false）。默认值为 false。

## 设计讨论

### 为什么 [gaplessPlayback] 的默认值是 false？

将 [gaplessPlayback] 的默认值设为 false，有助于避免出现展示过时或误导性信息的情况。考虑以下场景：

我们构建了一个 “Person” 组件，用于显示当前加载的人物头像 [Image] 及其姓名。我们可能会在任意时刻请求将新的人物加载到该组件中。假设当前已加载了某个人物，此时组件加载了新的人物。如果新的 [Image] 加载失败会怎样？

- 方案 A（[gaplessPlayback] = false）：新人物的姓名会与一张空白图像配对显示。

- 方案 B（[gaplessPlayback] = true）：组件会显示上一个人物的头像，配上新加载的人物姓名。

这就是默认值为 false 的原因。大多数情况下，当你更换 image provider 时，你不只是在更换图像，而是在移除旧组件、添加新组件，并且不希望它们之间存在任何关联。开启 [gaplessPlayback] 后，你可能会无意中打破这一预期，重用了旧组件。

### height

如果非空，要求图像具有该高度（以逻辑像素为单位）。

如果为 null，图像会选择一个最能保持其固有宽高比的尺寸。

强烈建议同时指定 [width] 和 [height]，或者将该组件置于会设置紧约束布局的上下文中，这样图像在加载过程中就不会改变尺寸。如果无法提前知道确切的图像尺寸，可考虑使用 [fit] 来调整图像渲染方式，以适配给定的宽度和高度。

### image

要显示的图像。

### isAntiAlias

是否以抗锯齿方式绘制图像。

抗锯齿可以缓解图像旋转时出现的锯齿伪影。

### loadingBuilder

指定图像仍在加载时向用户展示的组件的构建函数。

如果该值为 null，且图像是增量加载的（例如通过网络），用户将无法获知图像字节加载的进度提示。

有关如何解读传递给该构建函数的参数的更多信息，请参阅 [ImageLoadingBuilder] 的文档。

## 性能影响

如果为某张图像指定了 [loadingBuilder]，[Image] 组件很可能会在图像加载完成之前的每个[渲染管线帧](rendering/RendererBinding/drawFrame.html)都重建。这对于显示加载进度指示器这类场景很有用，但对于不依赖加载进度的更简单场景（例如显示一个静态的“正在加载”文字占位组件），使用 [frameBuilder] 通常就已足够，而且开销更小。

## 与 [frameBuilder] 的串联

如果一张图像还_同时_指定了 [frameBuilder]，两个构建函数会被串联起来：该构建函数的 `child` 参数会包含 [frameBuilder] 的_结果_。例如，考虑以下两个构建函数联合使用的情况：

{@macro flutter.widgets.Image.frameBuilder.chainedBuildersExample}

{@tool dartpad}
以下示例使用 [loadingBuilder]，在图像通过网络加载期间显示一个 [CircularProgressIndicator]。

** See code in examples/api/lib/widgets/image/image.loading_builder.0.dart **
{@end-tool}

在真实图像、较慢网络环境下运行时，上述示例会在图像加载期间渲染以下加载进度指示器，加载完成后再渲染完整图像。

{@animation 400 400 https://flutter.github.io/assets-for-api-docs/assets/widgets/loading_progress_image.mp4}

### matchTextDirection

是否按照 [TextDirection] 的方向绘制图像。

如果该值为 true，那么在 [TextDirection.ltr] 上下文中，图像会以左上角为原点绘制（图像“正常”的绘制方向）；而在 [TextDirection.rtl] 上下文中，图像会在水平方向以 -1 的缩放因子绘制，使原点位于右上角。

这偶尔用于从左到右语言环境设计的图像，在从右到左的环境中使用的场景。使用此选项时要小心，不要翻转带有固定阴影、文字或其他在翻转后会显得不正确的效果的图像。

如果该值为 true，作用域内必须存在一个环境 [Directionality] 组件。

### opacity

如果非空，[Animation] 的值会在绘制到画布之前，与每个图像像素的不透明度相乘。

相较于使用 [FadeTransition] 改变图像的不透明度，这种方式效率更高，因为它避免了创建新的合成图层。合成图层可能会使内存占用翻倍，因为图像会被绘制到一个离屏渲染目标上。

另请参阅：

- [AlwaysStoppedAnimation]，可用于从单个不透明度值创建 [Animation]。

### repeat

如何绘制布局边界内未被图像覆盖的部分。

### semanticLabel

图像的语义描述。

用于在 Android 上为 TalkBack、在 iOS 上为 VoiceOver 提供图像描述。

### width

如果非空，要求图像具有该宽度（以逻辑像素为单位）。

如果为 null，图像会选择一个最能保持其固有宽高比的尺寸。

强烈建议同时指定 [width] 和 [height]，或者将该组件置于会设置紧约束布局的上下文中，这样图像在加载过程中就不会改变尺寸。如果无法提前知道确切的图像尺寸，可考虑使用 [fit] 来调整图像渲染方式，以适配给定的宽度和高度。
