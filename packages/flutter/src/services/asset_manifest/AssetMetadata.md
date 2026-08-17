---
title: AssetMetadata
slug: AssetMetadata-class
---

包含某个资源的相关信息。

## 构造函数

### new

```dart
const AssetMetadata({
  required String key,
  required double? targetDevicePixelRatio,
  required bool main,
})
```

创建一个包含某个资源相关信息的对象。

## 实例属性

### key

该资源的键，即构建时 pubspec.yaml 文件中指定的资源路径。

### main

此资源是否为主资源。换句话说，如果该资源不是另一个资源的变体，则此值为 true。

### targetDevicePixelRatio

此资源最适配的设备像素比。这由资源文件所在父文件夹的名称决定。例如，如果父文件夹名为“3.0x”，该资源的目标设备像素比会被解读为 3。

如果父文件夹名不是“比例值 + x”的形式，则此值为 null。

更多信息请参阅[分辨率感知的图片资源](https://flutter.dev/to/resolution-aware-images)。
