---
title: createLocalImageConfiguration
slug: createLocalImageConfiguration-function
---

```dart
ImageConfiguration createLocalImageConfiguration(
  BuildContext context, {
  Size? size,
})
```

根据给定的 [BuildContext]（以及可选的 size）创建一个 [ImageConfiguration]。

这是必须传递给 [BoxPainter.paint] 和 [ImageProvider.resolve] 的对象。

如果不是在 build 方法中调用此函数，那么每当依赖项发生变化时都应该重新调用它，例如通过在 [State.didChangeDependencies] 中调用，以便捕捉到环境中的任何变化（例如设备像素比发生变化时）。

另请参阅：

- [ImageProvider]，其中有一个示例展示了该函数可能的用法。
