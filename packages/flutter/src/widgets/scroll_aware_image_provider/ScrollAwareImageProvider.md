---
title: ScrollAwareImageProvider
slug: ScrollAwareImageProvider-class
---

一个利用 [Scrollable.recommendDeferredLoadingForContext] 来避免在快速滚动时加载图片的 [ImageProvider]。

该提供者（provider）假定其内部包装的 [imageProvider] 正确使用了 [ImageCache]，因此不会尝试重新获取或解码缓存中已有的图片。

在该提供者上调用 [resolve] 会使其先获取图片的 key，然后依次检查以下情况：

1. 如果返回的 [ImageStream] 已完成，则结束。这种情况可能发生在调用方为该流设置了 completer 时。2. 如果 [ImageCache] 中已存在该图片 key 对应的 completer，则请求内部包装的提供者进行解析。这种情况可能发生在图片已被预缓存，或另一个 [ImageProvider] 已经解析过同一张图片时。3. 如果 [context] 已被释放，则结束。这种情况可能发生在调用方已被释放、不再关心该图片是否被解析时。4. 如果此时组件正在高速滚动，则等到下一帧开始时再回到第 1 步。5. 将图片加载工作委托给内部包装的提供者，并结束流程。

如果这个循环在第 1 步或第 3 步结束，[ImageStream] 将永远不会被标记为已完成，监听器也不会收到通知。

[Image] 组件会用该提供者包装其接收到的提供者，以避免为那些永远不会出现在屏幕上、或只会短暂可见的图片过度占用资源。

## 构造函数

### new

```dart
const ScrollAwareImageProvider({
  required DisposableBuildContext context,
  required ImageProvider<T> imageProvider,
})
```

创建一个 [ScrollAwareImageProvider]。

[context] 对象是使用该提供者的 [State] 所对应的 [BuildContext]，用于在 [resolve] 期间判断滚动速度。

[imageProvider] 用于创建 key 并加载图片。它不能为空，并且假定它以 [ImageProvider.resolveStreamForKey] 通常的方式与缓存交互。

## 实例属性

### context

可能被包裹在 [Scrollable] 内、也可能不是的上下文。

一旦在该上下文上调用了 [DisposableBuildContext.dispose]，该提供者就会停止尝试解析尚未解析完成的图片。

### imageProvider

被包装的图片提供者，[obtainKey] 和 [loadImage] 都会委托给它执行。
