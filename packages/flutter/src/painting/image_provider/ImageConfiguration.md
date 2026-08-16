---
title: ImageConfiguration
slug: ImageConfiguration-class
---

传递给 [ImageProvider.resolve] 方法、用于选择特定图片的配置信息。

另请参阅：

- [createLocalImageConfiguration]，基于 [Widget] 环境中的环境配置创建 [ImageConfiguration]。
- [ImageProvider]，使用 [ImageConfiguration] 对象确定要获取哪张图片。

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

创建一个对象，用于持有 [ImageProvider] 的配置信息。

所有参数均为可选。配置信息仅供参考，尽力而为。

## 静态属性

### empty

不提供任何额外信息的图片配置。

在没有任何上下文的情况下解析 [ImageProvider] 时很有用。

## 实例属性

### bundle

当 [ImageProvider] 需要 [AssetBundle] 但尚未选定时，优先使用的 [AssetBundle]。

### devicePixelRatio

图片显示位置的设备像素比。

### locale

用于选择图片的语言和地区。

### platform

应使用资源的目标 [TargetPlatform]。这使得图片可以按照与平台无关的方式指定，同时又能在不同平台上使用不同的资源，以匹配当地惯例（例如配色或阴影）。

### size

图片渲染时的尺寸。

### textDirection

用于选择图片的语言的阅读方向。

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

创建一个对象，用于持有 [ImageProvider] 的配置信息。

所有参数均为可选。配置信息仅供参考，尽力而为。
</content>
