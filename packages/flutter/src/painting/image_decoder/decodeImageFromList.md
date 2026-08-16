---
title: decodeImageFromList
slug: decodeImageFromList-function
---

```dart
Future<ui.Image> decodeImageFromList(Uint8List bytes)
```

根据字节列表创建图片。

此函数尝试将给定的字节解析为图片。如果解析成功，返回的 [Future] 会解析为已解码的图片；否则该 [Future] 会解析为 null。

如果图片是动图，此函数只返回第一帧。如果需要支持动图，请考虑使用 [instantiateImageCodec]。

此函数与 [decodeImageFromList] 的不同之处在于，它委托给 [PaintingBinding.instantiateImageCodecWithSize] 实现，因此可以在测试中被模拟（mock）。
