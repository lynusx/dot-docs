---
title: ImageStreamListener
slug: ImageStreamListener-class
---

用于接收图像加载通知的接口。

此类重写了 [operator ==] 和 [hashCode]，以比较监听器中的各个回调，这意味着如果将此类的一个实例添加为监听器（例如通过 [ImageStream.addListener]），在移除该监听器时可以实例化此类的*另一个不同*实例——只要所有相关回调都相等，该监听器就能被正确移除。

由 [ImageStream] 和 [ImageStreamCompleter] 使用。

## 构造函数

### new

```dart
const ImageStreamListener(
  ImageListener onImage, {
  ImageChunkListener? onChunk,
  ImageErrorListener? onError,
  bool reportErrors = true,
})
```

创建一个新的 [ImageStreamListener]。

## 实例属性

### onChunk

用于在图像加载过程中接收到一块字节数据时获得通知的回调。

此回调可能会被多次触发（例如与 [NetworkImage] 搭配使用时，图像字节通过网络增量加载），也可能完全不会触发（例如与 [MemoryImage] 搭配使用时，图像字节已经存在于内存中）。

在 [onImage] 回调触发之后，此回调也可能继续触发（例如对于多帧图像，在第一帧可用之后仍继续加载）。

### onError

用于在图像加载过程中发生错误时获得通知的回调。

如果加载过程中发生错误，将调用 [onError] 而非 [onImage]。

如果 [onError] 被调用且没有抛出异常，则该错误被视为已处理。错误处理器可以显式地重新抛出传给它的异常，以此安全地表明自己并未处理该异常。

如果某个图像流在首次遇到错误时没有任何监听器处理该错误，则会使用 [FlutterError.reportError] 报告该错误，并将 [FlutterErrorDetails.silent] 标志设为 true。如果该 completer 上曾注册过 [reportErrors] 为 false 的监听器，则会抑制这条报告。

### onImage

用于在图像可用时获得通知的回调。

此回调可能会被多次触发（例如驱动这些通知的 [ImageStreamCompleter] 本身被多次触发时）。此类情形的一个例子是包含多帧的图像（例如动图 GIF）。

有关如何解读该回调参数的更多信息，请参阅 [ImageListener] 的文档。

另请参阅：

- [onError]，如果加载过程中发生错误，将调用它而非 [onImage]。

### reportErrors

在此监听器从 [ImageStreamCompleter] 移除后，是否仍向 [FlutterError.onError] 报告错误。

默认值为 true。为 false 时，移除后到达的错误会被静默丢弃。当 [FlutterError.onError] 被配置为向服务器报告错误时，这一点会很有用。

当提供了 [Image.errorBuilder] 时，[Image] 组件会将此值设为 false。
