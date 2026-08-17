---
title: ImageByteFormat
slug: ImageByteFormat-enum
---

使用 [Image.toByteData] 时，返回的图像字节应采用的格式。

## 枚举值

### rawRgba

原始 RGBA 格式。

未编码的字节，采用逐行的 RGBA 形式，使用预乘 alpha，每通道 8 位。

### rawStraightRgba

原始直通 RGBA 格式。

未编码的字节，采用逐行的 RGBA 形式，使用直通（非预乘）alpha，每通道 8 位。

### rawUnmodified

原始未修改格式。

未编码的字节，采用图像原有的格式。例如，灰度图像每个像素可能只使用单个 8 位通道。

### rawExtendedRgba128

原始扩展范围 RGBA 格式。

未编码的字节，采用逐行的 RGBA 形式，使用直通（非预乘）alpha，每通道为 32 位浮点数（IEEE 754 binary32）。

用法示例：

```dart
import 'dart:ui' as ui;
import 'dart:typed_data';

Future<Map<String, double>> getFirstPixel(ui.Image image) async {
  final ByteData data =
      (await image.toByteData(format: ui.ImageByteFormat.rawExtendedRgba128))!;
  final Float32List floats = Float32List.view(data.buffer);
  return <String, double>{
    'r': floats[0],
    'g': floats[1],
    'b': floats[2],
    'a': floats[3],
  };
}
```

### png

PNG 格式。

一种用于图像的无损压缩格式。此格式非常适合边缘锐利的图像，例如截图或精灵图，以及带文字的图像，并支持透明度。PNG 格式支持任一维度最多 2,147,483,647 像素的图像，但实际上可用内存往往才是限制最大图像尺寸的更直接因素。

PNG 图像通常使用 `.png` 文件扩展名和 `image/png` MIME 类型。

另请参阅：

- <https://en.wikipedia.org/wiki/Portable_Network_Graphics>，维基百科上关于 PNG 的页面。
- <https://tools.ietf.org/rfc/rfc2083.txt>，PNG 标准。
