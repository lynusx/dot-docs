---
title: ImageLoadingBuilder
slug: ImageLoadingBuilder-typedef
---

```dart
typedef ImageLoadingBuilder =
    Widget Function(
      BuildContext context,
      Widget child,
      ImageChunkEvent? loadingProgress,
    )
```

[Image.loadingBuilder] 使用的函数签名，用于构建表示图像加载进度的组件。

这对于增量加载的图像（例如通过本地文件系统或网络加载的图像）很有用，应用希望借此向用户展示图像何时会被显示的提示信息。

`child` 参数包含默认的图像组件，保证非空。通常，该构建函数会以某种方式包裹 `child` 组件并返回包裹后的组件。如果该构建函数直接返回 `child`，效果将与 [Image.loadingBuilder] 为 null 时相同。

`loadingProgress` 参数包含图像加载的当前进度。图像加载期间该参数非空，但在以下情况下会为 null：

- 组件首次渲染，尚未加载任何字节时。
- 图像已完全加载并可供绘制时。

如果调用方实现了自定义的 [ImageProvider] 和 [ImageStream]（这种情况非常罕见），有可能产生在图像帧加载完成后仍继续触发图像分块事件的图像流。在这种情况下，`child` 参数将代表当前已完全加载的图像帧。

另请参阅：

- [Image.loadingBuilder]，它在 [Image] 组件中使用了此函数签名。
- [ImageChunkListener]，一个更底层的函数签名，用于监听原始的 [ImageChunkEvent]。
