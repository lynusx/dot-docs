---
title: AssetBundleImageProvider
slug: AssetBundleImageProvider-class
---

A subclass of [ImageProvider] that knows about [AssetBundle]s.

This factors out the common logic of [AssetBundle]-based [ImageProvider] classes, simplifying what subclasses must implement to just [obtainKey].

## 构造函数

### new

```dart
const AssetBundleImageProvider()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### loadBuffer

```dart
ImageStreamCompleter loadBuffer(
  AssetBundleImageKey key,
  DecoderBufferCallback decode,
)
```

override
Converts a key into an [ImageStreamCompleter], and begins fetching the image.

