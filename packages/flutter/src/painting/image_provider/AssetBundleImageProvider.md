---
title: AssetBundleImageProvider
slug: AssetBundleImageProvider-class
---

[ImageProvider] 的子类，能够识别 [AssetBundle]。

此类提取了基于 [AssetBundle] 的 [ImageProvider] 类的通用逻辑，使子类只需实现 [obtainKey] 即可。

## 构造函数

### new

```dart
const AssetBundleImageProvider()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

## 实例方法

### loadBuffer

```dart
ImageStreamCompleter loadBuffer(
  AssetBundleImageKey key,
  DecoderBufferCallback decode,
)
```

override
将键转换为 [ImageStreamCompleter]，并开始获取图片。
