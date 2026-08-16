---
title: ExactAssetImage
slug: ExactAssetImage-class
---

从 [AssetBundle] 获取图片，并将其与给定的缩放比例关联。

此实现要求在构造时显式指定 final 的 [assetName] 和 [scale]，并忽略传入 [resolve] 的配置中的设备像素比和尺寸信息。如需一个能感知分辨率、根据配置中的设备像素比和尺寸自动选择合适图片的变体，请参阅 [AssetImage]。

## 获取资源

获取应用自身提供的图片时，使用 [assetName] 参数指定要选择的资源名称。例如，假设有一个 `icons` 目录，其中包含图片 `heart.png`。首先，项目的 `pubspec.yaml` 需要在 `flutter` 部分声明该资源：

```yaml
flutter:
  assets:
    - icons/heart.png
```

然后，若要获取该图片并将其与缩放比例 `1.5` 关联，可使用：

{@tool snippet}

```dart
const ExactAssetImage('icons/heart.png', scale: 1.5)
```

{@end-tool}

## 包中的资源

要从某个包中获取资源，必须提供 [package] 参数。例如，假设上述目录结构位于名为 `my_icons` 的包中，则获取该图片的方式为：

{@tool snippet}

```dart
const ExactAssetImage('icons/heart.png', scale: 1.5, package: 'my_icons')
```

{@end-tool}

包本身使用的资源同样应按上述方式，使用 [package] 参数来获取。

如果目标资源已在包的 `pubspec.yaml` 中声明，它会自动随应用一起打包。特别是，包自身使用的资源必须在其 `pubspec.yaml` 中声明。

包也可以选择将资源放在其 `lib/` 文件夹中，而不在 `pubspec.yaml` 中声明。在这种情况下，若要打包这些图片，应用必须指明需要包含哪些资源。例如，一个名为 `fancy_backgrounds` 的包可能包含：

lib/backgrounds/background1.png lib/backgrounds/background2.png lib/backgrounds/background3.png

例如，若要包含第一张图片，应用的 `pubspec.yaml` 应在 `assets` 部分声明它：

```yaml
assets:
  - packages/fancy_backgrounds/backgrounds/background1.png
```

`lib/` 是隐含的，因此不应包含在资源路径中。

另请参阅：

- [Image.asset]，是使用指定缩放比例时、由 [ExactAssetImage] 支持的 [Image] 组件的简写形式。

## 构造函数

### new

```dart
const ExactAssetImage(
  String assetName, {
  double scale = 1.0,
  AssetBundle? bundle,
  String? package,
})
```

创建一个对象，用于从资源包中获取给定图片。

[scale] 参数默认为 1。[bundle] 参数可以为 null，此时将改用传入 [resolve] 调用的 [ImageConfiguration] 中提供的 bundle。

获取包含在某个包中的资源时，[package] 参数必须非空。详情请参阅 [ExactAssetImage] 类本身的文档。

## 实例属性

### assetName

资源的名称。

### bundle

获取该图片所使用的 bundle。

如果提供的 [bundle] 为 null，将改用传入 [resolve] 调用的 [ImageConfiguration] 中提供的 bundle。如果该值也为 null，则使用 [rootBundle]。

该图片通过调用给定 [bundle] 的 [AssetBundle.load] 方法获取，使用的键由 [keyName] 指定。

### keyName

no setter
用于从 [bundle] 获取资源的键，即传递给 [AssetBundle.load] 的参数。

### package

图片所属包的名称。详情请参阅 [ExactAssetImage] 类本身的文档。

### scale

该图片 [ImageInfo] 对象中使用的缩放比例。
</content>
