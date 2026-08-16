---
title: AssetBundleImageKey
slug: AssetBundleImageKey-class
---

通过 [AssetImage] 或 [ExactAssetImage] 获取图片时使用的键。

用于在 [imageCache] 中精确标识该资源。

## 构造函数

### new

```dart
const AssetBundleImageKey({
  required AssetBundle bundle,
  required String name,
  required double scale,
})
```

为 [AssetImage] 或 [AssetBundleImageProvider] 创建键。

## 实例属性

### bundle

获取该图片所使用的 bundle。

该图片通过调用给定 [bundle] 的 [AssetBundle.load] 方法获取，使用的键由 [name] 指定。

### name

用于从 [bundle] 获取资源的键，即传递给 [AssetBundle.load] 的参数。

### scale

该图片 [ImageInfo] 对象中使用的缩放比例。
