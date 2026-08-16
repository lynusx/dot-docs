---
title: ImageSizeInfo
slug: ImageSizeInfo-class
---

跟踪 [dart:ui.Image] 所占用的字节数，并将其与不做缩放绘制该图像所需的字节数进行比较。

## 构造函数

### new

```dart
const ImageSizeInfo({
  String? source,
  required Size displaySize,
  required Size imageSize,
})
```

创建一个对象，用于跟踪 [dart:ui.Image] 的底层尺寸，并将其与在 [Canvas] 上的显示尺寸进行比较。

框架在将图像绘制到画布上时会使用此类，向 `dart:developer` 的 [postEvent] 报告信息；如果设置了 [debugOnPaintImage] 回调，也会用它向该回调报告信息。

## 实例属性

### decodedSizeInBytes

无设置器
该图像在内存中占用的字节数。

### displaySize

图像将被渲染的区域尺寸。

### displaySizeInBytes

无设置器
不做缩放渲染该图像所需的字节数。

### imageSize

该图像已解码到的尺寸。

### source

此图像的唯一标识符，例如其资源路径或网络 URL。

## 实例方法

### toJson

```dart
Map<String, Object?> toJson()
```

返回此对象的 JSON 可编码表示形式。
