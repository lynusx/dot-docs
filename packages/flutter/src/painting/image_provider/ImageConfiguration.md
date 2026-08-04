---
title: ImageConfiguration
slug: ImageConfiguration-class
---

Configuration information passed to the [ImageProvider.resolve] method to select a specific image.

See also:

- [createLocalImageConfiguration], which creates an [ImageConfiguration] based on ambient configuration in a [Widget] environment.
- [ImageProvider], which uses [ImageConfiguration] objects to determine which image to obtain.

## 构造函数

### new

```dart
const ImageConfiguration({
  AssetBundle? bundle,
  double? devicePixelRatio,
  ui.Locale? locale,
  TextDirection? textDirection,
  Size? size,
  TargetPlatform? platform,
})
```

Creates an object holding the configuration information for an [ImageProvider].

All the arguments are optional. Configuration information is merely advisory and best-effort.

## 静态属性

### empty
An image configuration that provides no additional information.

Useful when resolving an [ImageProvider] without any context.

## 实例属性

### bundle
The preferred [AssetBundle] to use if the [ImageProvider] needs one and does not have one already selected.

### devicePixelRatio
The device pixel ratio where the image will be shown.

### locale
The language and region for which to select the image.

### platform
The [TargetPlatform] for which assets should be used. This allows images to be specified in a platform-neutral fashion yet use different assets on different platforms, to match local conventions e.g. for color matching or shadows.

### size
The size at which the image will be rendered.

### textDirection
The reading direction of the language for which to select the image.

## 实例方法

### copyWith

```dart
ImageConfiguration copyWith({
  AssetBundle? bundle,
  double? devicePixelRatio,
  ui.Locale? locale,
  TextDirection? textDirection,
  Size? size,
  TargetPlatform? platform,
})
```

Creates an object holding the configuration information for an [ImageProvider].

All the arguments are optional. Configuration information is merely advisory and best-effort.

