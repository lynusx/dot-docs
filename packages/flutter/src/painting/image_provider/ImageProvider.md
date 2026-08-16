---
title: ImageProvider
slug: ImageProvider-class
---

标识一张图片，但不确定最终具体使用哪个资源。这样可以先标识一组图片，之后再根据环境（例如设备像素比）解析出精确的图片。

要从 [ImageProvider] 获取 [ImageStream]，可调用 [resolve] 方法并传入一个 [ImageConfiguration] 对象。

[ImageProvider] 使用全局的 [imageCache] 来缓存图片。

类型参数 `T` 表示解析后配置的对象类型，同时也是图片缓存中键所使用的类型。该类型应为不可变类型，并实现 [==] 运算符和 [hashCode] 获取器。子类应继承带有显式 `T` 类型参数的 [ImageProvider] 变体。

将该类型用作参数时（此时任何图片提供者都可接受），无需指定类型参数。

支持以下图片格式：{@macro dart.ui.imageFormats}

## 图片解析的生命周期

调用 [resolve] 方法后，[ImageProvider] 会经历以下生命周期来解析图片：

1. 使用 [createStream] 创建一个 [ImageStream] 并返回给调用者。当图片解码完成、可以显示，或发生错误时，将通过该流与调用者通信。 2. 使用 [obtainKey] 获取图片的键。调用此方法可能会异步地向 zone 抛出异常，或同步地向调用栈抛出异常。为处理这种情况，系统会创建一个错误处理器，同时捕获同步和异步错误，确保错误能路由给正确的消费者。该错误处理器会被传递给 [resolveStreamForKey] 和 [ImageCache]。 3. 如果成功获取到键，就会使用该键调度图片的解析。这一步由 [resolveStreamForKey] 处理。如果该方法判断图片已不再需要，可能会中途终止；它也可能使用提供的 [ImageErrorListener] 报告错误、尽可能从缓存中设置 completer，或者调用 [loadImage] 获取编码后的图片字节并调度解码。 4. [loadImage] 方法负责获取编码字节，并使用提供的 [ImageDecoderCallback] 对其进行解码。该方法在使用 [ImageErrorListener] 报告错误的上下文中被调用。

子类通常只需实现 [loadImage] 和 [obtainKey] 方法。如果子类需要对 [ImageStream] 类型进行更细粒度的控制，必须重写 [createStream]。如果子类需要对解析过程进行更细粒度的控制（例如延迟调用 [loadImage]），必须重写 [resolveStreamForKey]。

[resolve] 方法被标记为 [nonVirtual]，以便正确组合多个 [ImageProvider]，并让基类能够为后续方法正确设置错误处理。

## 使用 [ImageProvider]

{@tool snippet}

以下代码展示了编写一个完全遵循 [ImageProvider] 和 [Widget] 协议的组件所需的代码。（它本质上是 [Image] 组件的一个精简版本。）

```dart
class MyImage extends StatefulWidget {
  const MyImage({
    super.key,
    required this.imageProvider,
  });

  final ImageProvider imageProvider;

  @override
  State<MyImage> createState() => _MyImageState();
}

class _MyImageState extends State<MyImage> {
  ImageStream? _imageStream;
  ImageInfo? _imageInfo;

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    // 这里调用 _getImage 是因为如果依赖发生变化，就需要再次调用
    // createLocalImageConfiguration()，以防变化涉及该方法用到的
    // DefaultAssetBundle、MediaQuery 等。
    _getImage();
  }

  @override
  void didUpdateWidget(MyImage oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (widget.imageProvider != oldWidget.imageProvider) {
      _getImage();
    }
  }

  void _getImage() {
    final ImageStream? oldImageStream = _imageStream;
    _imageStream = widget.imageProvider.resolve(createLocalImageConfiguration(context));
    if (_imageStream!.key != oldImageStream?.key) {
      // 如果键相同，说明返回的是同一张图片，因此不需要更新监听器；
      // 但如果键发生了变化，则必须确保将监听器切换到新的图片流。
      final ImageStreamListener listener = ImageStreamListener(_updateImage);
      oldImageStream?.removeListener(listener);
      _imageStream!.addListener(listener);
    }
  }

  void _updateImage(ImageInfo imageInfo, bool synchronousCall) {
    setState(() {
      // 每当图片发生变化时触发重建。
      _imageInfo?.dispose();
      _imageInfo = imageInfo;
    });
  }

  @override
  void dispose() {
    _imageStream?.removeListener(ImageStreamListener(_updateImage));
    _imageInfo?.dispose();
    _imageInfo = null;
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return RawImage(
      image: _imageInfo?.image, // 这是一个 dart:ui 的 Image 对象
      scale: _imageInfo?.scale ?? 1.0,
    );
  }
}
```

{@end-tool}

## 创建 [ImageProvider]

{@tool sample}
在此示例中，创建了 [NetworkImage] 的一个变体，它会通过图片 URL 中的查询参数，将所有 [ImageConfiguration] 信息（语言环境、平台、尺寸等）传递给服务器。

** See code in examples/api/lib/painting/image_provider/image_provider.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const ImageProvider()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

## 实例方法

### createStream

```dart
ImageStream createStream(ImageConfiguration configuration)
```

由 [resolve] 调用，用于创建其返回的 [ImageStream]。

如果子类需要返回 [ImageStream] 的某个子类，应重写此方法而不是 [resolve]。此处创建的流会被传递给 [resolveStreamForKey]。

### evict

```dart
Future<bool> evict({
  ImageCache? cache,
  ImageConfiguration configuration = ImageConfiguration.empty,
})
```

从图片缓存中驱逐一个条目。

返回一个 [Future]，指示该值是否被成功移除。

所使用的 [ImageProvider] 不必是传给 [Image] 组件的那个实例，但它创建的键必须与该实例的键相等。

[cache] 参数是可选的，默认为全局图片缓存。

[configuration] 参数是可选的，默认为 [ImageConfiguration.empty]。

{@tool snippet}

以下示例代码展示了如何使用具有匹配 URL 的 [NetworkImage]，来驱逐通过 [Image] 组件加载的图片。

```dart
class MyWidget extends StatelessWidget {
  const MyWidget({
    super.key,
    this.url = ' ... ',
  });

  final String url;

  @override
  Widget build(BuildContext context) {
    return Image.network(url);
  }

  void evictImage() {
    final NetworkImage provider = NetworkImage(url);
    provider.evict().then<void>((bool success) {
      if (success) {
        debugPrint('removed image!');
      }
    });
  }
}
```

{@end-tool}

### loadBuffer

```dart
ImageStreamCompleter loadBuffer(T key, DecoderBufferCallback decode)
```

将键转换为 [ImageStreamCompleter]，并开始获取图片。

此方法已废弃，请改为实现 [loadImage]。

[decode] 回调提供获取图片编解码器的逻辑。

另请参阅：

- [ResizeImage]，用于修改键以适应缓存尺寸。

### loadImage

```dart
ImageStreamCompleter loadImage(T key, ImageDecoderCallback decode)
```

将键转换为 [ImageStreamCompleter]，并开始获取图片。

出于向后兼容的考虑，此方法的默认实现会返回一个对象，使 [resolveStreamForKey] 转而查询 [loadBuffer]。但是，该接口的实现者应该只重写此方法，而不应重写已废弃的 [loadBuffer]。

[decode] 回调提供获取图片编解码器的逻辑。

另请参阅：

- [ResizeImage]，用于修改键以适应缓存尺寸。

### obtainCacheStatus

```dart
Future<ImageCacheStatus?> obtainCacheStatus({
  required ImageConfiguration configuration,
  ImageErrorListener? handleError,
})
```

返回此 [ImageProvider] 所创建的键对应的缓存位置。

该位置可能是 [ImageCacheStatus.untracked]，表示此图片提供者的键在 [ImageCache] 中不可用。

如果 `handleError` 参数为 null，错误将被报告给 [FlutterError.onError]，此方法将返回 null。

返回值最终为 null 表示发生了错误。

### obtainKey

```dart
Future<T> obtainKey(ImageConfiguration configuration)
```

将 [ImageProvider] 的设置与 [ImageConfiguration] 一起转换为一个键，用于精确描述要加载的图片。

键的类型由子类决定。它是一个能明确标识 [loadImage] 方法将要获取的图片（_包括其缩放比例_）的值。给定相同构造函数参数和 [ImageConfiguration] 对象的不同 [ImageProvider]，应返回彼此 '==' 相等的键（可以通过让键使用一个自身实现了 [==] 的类来实现）。

如果结果可以同步确定，此函数应返回一个 [SynchronousFuture]。这样可以让图片解析在一帧内同步完成，而不必延迟图片加载。

### resolve

```dart
ImageStream resolve(ImageConfiguration configuration)
```

使用给定的 `configuration` 解析此图片提供者，返回一个 [ImageStream]。

这是 [ImageProvider] 类层次结构的公共入口点。

子类应实现此方法所使用的 [obtainKey] 和 [loadImage]。如果需要更改所使用的 [ImageStream] 实现，应重写 [createStream]。如果需要管理图片的实际解析过程，应重写 [resolveStreamForKey]。

更多信息请参阅 [ImageProvider] 上关于生命周期的文档。

### resolveStreamForKey

```dart
void resolveStreamForKey(
  ImageConfiguration configuration,
  ImageStream stream,
  T key,
  ImageErrorListener handleError,
)
```

由 [resolve] 调用，并传入 [obtainKey] 返回的键。

如果子类需要直接使用键，应重写此方法，而不是调用 [obtainKey]。[resolve] 方法会设置适当的错误处理防护，以确保错误能冒泡到框架中正确的位置，并通过 [handleError] 参数将这些防护传递给此方法。

如果发生多个错误，或者同一个错误既同步抛入当前调用栈、又抛入外层 [Zone]，此方法的实现可以安全地多次调用 [handleError]。

默认实现使用该键与 [ImageCache] 交互，调用 [ImageCache.putIfAbsent] 并通知 [stream] 的监听器。不调用 super 的实现者，应自行正确使用 [ImageCache]。
</content>
