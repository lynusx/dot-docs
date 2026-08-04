---
title: AssetMetadata
slug: AssetMetadata-class
---

Contains information about an asset.

## 构造函数

### new

```dart
const AssetMetadata({
  required String key,
  required double? targetDevicePixelRatio,
  required bool main,
})
```

Creates an object containing information about an asset.

## 实例属性

### key
The asset's key, which is the path to the asset specified in the pubspec.yaml file at build time.

### main
Whether or not this is a main asset. In other words, this is true if this asset is not a variant of another asset.

### targetDevicePixelRatio
The device pixel ratio that this asset is most ideal for. This is determined by the name of the parent folder of the asset file. For example, if the parent folder is named "3.0x", the target device pixel ratio of that asset will be interpreted as 3.

This will be null if the parent folder name is not a ratio value followed by an "x".

See [Resolution-aware image assets](https://flutter.dev/to/resolution-aware-images) for more information.

