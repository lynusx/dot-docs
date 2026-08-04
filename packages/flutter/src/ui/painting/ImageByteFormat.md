---
title: ImageByteFormat
slug: ImageByteFormat-enum
---

The format in which image bytes should be returned when using [Image.toByteData].

## 枚举值

### rawRgba
Raw RGBA format.

Unencoded bytes, in RGBA row-primary form with premultiplied alpha, 8 bits per channel.

### rawStraightRgba
Raw straight RGBA format.

Unencoded bytes, in RGBA row-primary form with straight alpha, 8 bits per channel.

### rawUnmodified
Raw unmodified format.

Unencoded bytes, in the image's existing format. For example, a grayscale image may use a single 8-bit channel for each pixel.

### rawExtendedRgba128
Raw extended range RGBA format.

Unencoded bytes, in RGBA row-primary form with straight alpha, 32 bit float (IEEE 754 binary32) per channel.

Example usage:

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
PNG format.

A loss-less compression format for images. This format is well suited for images with hard edges, such as screenshots or sprites, and images with text. Transparency is supported. The PNG format supports images up to 2,147,483,647 pixels in either dimension, though in practice available memory provides a more immediate limitation on maximum image size.

PNG images normally use the `.png` file extension and the `image/png` MIME type.

See also:

- <https://en.wikipedia.org/wiki/Portable_Network_Graphics>, the Wikipedia page on PNG.
- <https://tools.ietf.org/rfc/rfc2083.txt>, the PNG standard.

