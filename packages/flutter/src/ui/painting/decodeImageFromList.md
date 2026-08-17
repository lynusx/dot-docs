---
title: decodeImageFromList
slug: decodeImageFromList-function
---

```dart
void decodeImageFromList(
  Uint8List list,
  ImageDecoderCallback callback,
)
```

从字节数组中加载单帧图像，得到一个 [Image] 对象。

这是围绕 [instantiateImageCodec] 的一个便捷封装。建议优先使用 [instantiateImageCodec]，它同时支持多帧图像，并提供更好的错误处理；此函数会吞掉异步错误。
