---
title: precacheImage
slug: precacheImage-function
---

```dart
Future<void> precacheImage(
  ImageProvider provider,
  BuildContext context, {
  Size? size,
  ImageErrorListener? onError,
})
```

将图像预先获取到图像缓存中。

返回一个 [Future]，当该 [ImageProvider] 产出的第一张图像可用或加载失败时，该 Future 会完成。

如果该图像之后被 [Image]、[BoxDecoration] 或 [FadeInImage] 使用，加载速度很可能会更快。图像的使用方不需要使用同一个 [ImageProvider] 实例。只要两个图像共享相同的 key，且该图像仍被缓存持有，[ImageCache] 就能找到该图像。

如果缓存被禁用、图像过大，或自定义 [ImageCache] 实现了其他判定条件，缓存可能会拒绝保留该图像。

只要传递给 [ImageCache.putIfAbsent] 的图像所对应的 [ImageStreamCompleter] 至少还有一个监听者，[ImageCache] 就会持有对该图像的引用。此方法会在其 Future 完成后，等到该帧结束才会释放自身的监听者。这让调用方有机会在必要时监听该流。调用方可以通过调用 [ImageProvider.obtainCacheStatus] 来判断该图像最终是否进入了缓存。如果它仅以 [ImageCacheStatus.live] 状态持有，而调用方希望将已解析的图像保留在内存中，调用方应立即调用 `provider.resolve` 并为返回的 [ImageStream] 添加一个监听者。即使该图像原本不适合放入缓存，只要调用方还未从流中移除其监听者，该图像就会一直被固定在内存中。

调用方在内存中固定大图像或大量图像时应保持谨慎，因为这可能导致内存耗尽，进而被操作系统终止进程。可用物理内存越低，调用方就越容易遇到 OOM（内存溢出）问题。这类问题通常表现为进程立即被终止，有时不会伴随任何其他错误信息。

[BuildContext] 和 [Size] 用于选择图像配置（参见 [createLocalImageConfiguration]）。

即使预缓存失败，返回的 Future 也不会以错误状态完成。可以使用 `onError` 参数手动处理预缓存过程中的错误。

另请参阅：

- [ImageCache]，用于持有可能被复用的图像。
