---
title: AssetBundleImageKey
slug: AssetBundleImageKey-class
---

Key for the image obtained by an [AssetImage] or [ExactAssetImage].

This is used to identify the precise resource in the [imageCache].

## 构造函数

### new

```dart
const AssetBundleImageKey({
  required AssetBundle bundle,
  required String name,
  required double scale,
})
```

Creates the key for an [AssetImage] or [AssetBundleImageProvider].

## 实例属性

### bundle
The bundle from which the image will be obtained.

The image is obtained by calling [AssetBundle.load] on the given [bundle] using the key given by [name].

### name
The key to use to obtain the resource from the [bundle]. This is the argument passed to [AssetBundle.load].

### scale
The scale to place in the [ImageInfo] object of the image.

