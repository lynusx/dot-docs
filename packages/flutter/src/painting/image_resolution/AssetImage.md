---
title: AssetImage
slug: AssetImage-class
---

从 [AssetBundle] 中获取图片，根据上下文确定要使用的具体图片。

给定一个主资源和一组变体资源，AssetImage 会根据传递给 [resolve] 的配置中提供的设备像素比和尺寸，为当前上下文选择最合适的资源。

如果要在不进行任何资源解析的情况下，从资源包中显示特定图片，请使用 [AssetBundleImageProvider]。

## 按不同像素密度命名匹配资源

主资源默认对应标称像素比 1.0。要指定面向不同像素比的资源，需将变体资源放置在应用资源包内、名称形如 "Nx" 的子目录中，其中 N 是该资源对应的标称设备像素比。

例如，假设一个应用想使用名为 "heart.png" 的图标。此图标分别有 1.0（主图标）、2.0 和 4.0 像素比的版本（变体）。此时资源包应包含以下资源：

heart.png 2.0x/heart.png 4.0x/heart.png

在设备像素比为 1.0 的设备上，选中的图片会是 heart.png；在设备像素比为 2.0 的设备上，选中的图片会是 2.0x/heart.png；在设备像素比为 4.0 的设备上，选中的图片会是 4.0x/heart.png。

当设备的设备像素比与现有资源都不完全匹配时，会选择"最佳匹配"。哪个资源是最佳选择取决于屏幕。低分辨率屏幕（设备像素比严格小于 2.0）使用与高分辨率屏幕不同的匹配算法。这是因为在低分辨率屏幕上，用户能看到物理像素，放大产生的瑕疵（例如边缘模糊）更为明显，因此如果有更高分辨率的资源可用，会优先选择它。对于高分辨率屏幕，由于用户看不到单个物理像素，会选择像素比与屏幕设备像素比最接近的资源变体。

例如，对于设备像素比为 1.25 的屏幕，选中的图片会是 2.0x/heart.png，尽管 heart.png（即 1.0）在数值上更接近。这是因为该屏幕被视为低分辨率屏幕。对于设备像素比为 2.25 的屏幕，选中的图片同样会是 2.0x/heart.png，这是因为该屏幕被视为高分辨率屏幕，将 2.0x 的图片放大到 2.25 不会产生明显的放大瑕疵。然而，对于设备像素比为 3.25 的屏幕，选中的图片会是 4.0x/heart.png，因为它比起 2.0 更接近 4.0。

如果屏幕设备像素比与图片的设备像素比之间差距较大，选择超出必要分辨率的图片可能会明显浪费更多内存。为了降低内存占用，可以考虑提供更多的图片变体。在上面的示例中，添加一个 3.0x/heart.png 变体，能改善设备像素比在 3.0 到 3.5 之间的屏幕的内存占用情况。

可以通过将 [ImageConfiguration.devicePixelRatio] 设置为不同于默认值的值，使用 [ImageConfiguration] 来自定义图片变体的选择方式。默认值是由 [createLocalImageConfiguration] 根据 [MediaQueryData.devicePixelRatio] 得出的。

只要变体资源处于相同层级，资源所在的目录层级并不重要；也就是说，以下结构同样是有效的资源包结构：

icons/heart.png icons/1.5x/heart.png icons/2.0x/heart.png

assets/icons/3.0x/heart.png 就是 assets/icons/heart.png 的一个有效变体。

## 获取资源

获取应用自身提供的图片时，使用 [assetName] 参数指定要选择的资源名称。以上面的结构为例，首先，项目的 `pubspec.yaml` 应在 `flutter` 部分中声明其资源：

```yaml
flutter:
  assets:
    - icons/heart.png
```

然后，使用以下方式获取该图片：

```dart
const AssetImage('icons/heart.png')
```

{@tool snippet}

以下代码展示了编写一个完全遵循 [AssetImage] 和 [Widget] 协议的组件所需的代码。（本质上，这是专为 [AssetImage] 打造的一个精简版 [Image] 组件。）

```dart
class MyImage extends StatefulWidget {
  const MyImage({
    super.key,
    required this.assetImage,
  });

  final AssetImage assetImage;

  @override
  State<MyImage> createState() => _MyImageState();
}

class _MyImageState extends State<MyImage> {
  ImageStream? _imageStream;
  ImageInfo? _imageInfo;

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    // 我们在这里调用 _getImage，是因为如果依赖发生变化，createLocalImageConfiguration()
    // 就需要被重新调用——这些变化可能涉及该方法用到的 DefaultAssetBundle、
    // MediaQuery 等。
    _getImage();
  }

  @override
  void didUpdateWidget(MyImage oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (widget.assetImage != oldWidget.assetImage) {
      _getImage();
    }
  }

  void _getImage() {
    final ImageStream? oldImageStream = _imageStream;
    _imageStream = widget.assetImage.resolve(createLocalImageConfiguration(context));
    if (_imageStream!.key != oldImageStream?.key) {
      // 如果键相同，说明我们得到的是同一张图片，因此不需要更新监听器。
      // 但如果键发生了变化，就必须确保将监听器切换到新的图片流。
      final ImageStreamListener listener = ImageStreamListener(_updateImage);
      oldImageStream?.removeListener(listener);
      _imageStream!.addListener(listener);
    }
  }

  void _updateImage(ImageInfo imageInfo, bool synchronousCall) {
    setState(() {
      // 图片发生变化时触发重建。
      _imageInfo?.dispose();
      _imageInfo = imageInfo;
    });
  }

  @override
  void dispose() {
    _imageStream?.removeListener(ImageStreamListener(_updateImage));
    _imageInfo?.dispose();
    _imageInfo = null;
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return RawImage(
      image: _imageInfo?.image, // 这是一个 dart:ui 的 Image 对象
      scale: _imageInfo?.scale ?? 1.0,
    );
  }
}
```

{@end-tool}

## 包中的资源

要从包中获取资源，必须提供 [package] 参数。例如，假设上面的结构位于一个名为 `my_icons` 的包内，则可以这样获取该图片：

```dart
const AssetImage('icons/heart.png', package: 'my_icons')
```

包自身使用的资源，同样应按上述方式使用 [package] 参数来获取。

如果目标资源已在包的 `pubspec.yaml` 中声明，它就会随应用自动打包。特别地，包自身使用的资源必须在其 `pubspec.yaml` 中声明。

包也可以选择将资源放在其 'lib/' 文件夹中，而不在 `pubspec.yaml` 中声明。在这种情况下，若要打包这些图片，应用必须指明要包含哪些资源。例如，一个名为 `fancy_backgrounds` 的包可能具有以下资源：

lib/backgrounds/background1.png lib/backgrounds/background2.png lib/backgrounds/background3.png

例如，要包含第一张图片，应用的 `pubspec.yaml` 应在 `assets` 部分中声明它：

```yaml
assets:
  - packages/fancy_backgrounds/backgrounds/background1.png
```

`lib/` 是隐含的，因此不应包含在资源路径中。

另请参阅：

- [Image.asset]，是不指定缩放比例时由 [AssetImage] 支持的 [Image] 组件的简写形式。

## 构造函数

### new

```dart
const AssetImage(String assetName, {AssetBundle? bundle, String? package})
```

创建一个对象，用于从资源包中获取图片。

[assetName] 参数应指定待选图片集合中主资源的名称。获取包中包含的资源时，[package] 参数必须不为 null。详情请参阅 [AssetImage] 类本身的文档。

## 实例属性

### assetName

待选图片集合中主资源的名称。详情请参阅 [AssetImage] 类本身的文档。

### bundle

用于获取该图片的资源包。

如果提供的 [bundle] 为 null，则改用传递给 [resolve] 调用的 [ImageConfiguration] 中提供的资源包。如果该资源包同样为 null，则使用 [rootBundle]。

该图片是通过在给定的 [bundle] 上调用 [AssetBundle.load]、并使用 [keyName] 给出的键来获取的。

### keyName

no setter
用于生成获取该资源所需键的名称。对于本地资源，此名称即为 [assetName]；对于来自包的资源，会在 [assetName] 前加上 `packages/<package_name>/` 前缀。

### package

包含该图片的包的名称。详情请参阅 [AssetImage] 类本身的文档。
