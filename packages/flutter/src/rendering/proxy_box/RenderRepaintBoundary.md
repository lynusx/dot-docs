---
title: RenderRepaintBoundary
slug: RenderRepaintBoundary-class
---

为其子级创建一个独立的显示列表（display list）。

此渲染对象为其子级创建一个独立的显示列表，如果该子树的重绘时机与树中周围部分不同，这样做可以提升性能。具体来说，当子级不重绘而父级重绘时，我们可以复用之前记录的显示列表。同样，当子级重绘而周围树不重绘时，我们可以只重新记录子级的显示列表，而不必重新记录周围树的显示列表。

在某些情况下，需要放置_两个_（或更多）重绘边界才能获得实际效果。例如，考虑一个显示未读数量和邮件列表的邮件应用。每当有新邮件到达时，列表会更新，未读数量也会更新。如果这两部分中只有一个位于重绘边界之内，那么每次都会导致整个应用重绘。反之，如果两者都位于重绘边界之内，那么一封新邮件只会改变应用的这两部分，应用的其余部分不会重绘。

要判断某个特定的 RenderRepaintBoundary 是否有用，可以在调试模式下运行你的应用，按典型方式与其交互，然后调用 [debugDumpRenderTree]。每个 RenderRepaintBoundary 都会给出重绘边界发挥作用与未发挥作用的比例。也可以分别使用 [debugAsymmetricPaintCount] 和 [debugSymmetricPaintCount] 以编程方式查看这些计数。

## 构造函数

### new

```dart
RenderRepaintBoundary({RenderBox? child})
```

在 [child] 周围创建一个重绘边界。

## 实例属性

### debugAsymmetricPaintCount

no setter
此渲染对象在父级未绘制的情况下重绘、或父级重绘而此对象未重绘的次数。当在渲染树的某个接缝处使用重绘边界，且该处父级与子级往往在完全不同的时机重绘时，这可以通过减少每帧需要记录的绘制操作数量来提升性能。

仅在启用断言时有效。在发布版构建中始终返回零。

可使用 [debugResetMetrics] 重置。关于父级与子级同时重绘次数的对应计数，参见 [debugSymmetricPaintCount]。

### debugSymmetricPaintCount

no setter
此渲染对象与其父级同时重绘的次数。重绘边界只有在父级和子级于不同时机绘制时才有用。当两者同时绘制时，该重绘边界就是多余的，甚至可能让性能变得更差。

仅在启用断言时有效。在发布版构建中始终返回零。

可使用 [debugResetMetrics] 重置。关于仅父级或仅子级绘制次数的对应计数，参见 [debugAsymmetricPaintCount]。

## 实例方法

### debugResetMetrics

```dart
void debugResetMetrics()
```

将 [debugSymmetricPaintCount] 和 [debugAsymmetricPaintCount] 的计数重置为零。

仅在启用断言时有效。在发布版构建中不执行任何操作。

### toImage

```dart
Future<ui.Image> toImage({double pixelRatio = 1.0})
```

捕获此渲染对象及其子级当前状态的图像。

返回的 [ui.Image] 包含未压缩的原始 RGBA 字节，尺寸为该渲染对象的尺寸乘以 [pixelRatio]。

要使用 [toImage]，该渲染对象必须已经历过绘制阶段（即 [debugNeedsPaint] 必须为 false）。

[pixelRatio] 描述了逻辑像素与输出图像尺寸之间的缩放比例。它与设备的 [dart:ui.FlutterView.devicePixelRatio] 无关，因此指定 1.0（默认值）会让逻辑像素与输出图像中的像素之间形成 1:1 的映射。

{@tool snippet}

以下示例展示了如何从 `RepaintBoundary` 上的 `GlobalKey` 生成一张 PNG 图片：

```dart
class PngHome extends StatefulWidget {
  const PngHome({super.key});

  @override
  State<PngHome> createState() => _PngHomeState();
}

class _PngHomeState extends State<PngHome> {
  GlobalKey globalKey = GlobalKey();

  Future<void> _capturePng() async {
    final RenderRepaintBoundary boundary = globalKey.currentContext!.findRenderObject()! as RenderRepaintBoundary;
    final ui.Image image = await boundary.toImage();
    final ByteData? byteData = await image.toByteData(format: ui.ImageByteFormat.png);
    final Uint8List pngBytes = byteData!.buffer.asUint8List();
    print(pngBytes);
  }

  @override
  Widget build(BuildContext context) {
    return RepaintBoundary(
      key: globalKey,
      child: Center(
        child: TextButton(
          onPressed: _capturePng,
          child: const Text('Hello World', textDirection: TextDirection.ltr),
        ),
      ),
    );
  }
}
```

{@end-tool}

另请参阅：

- [OffsetLayer.toImage]，图层层面的类似 API。
- [dart:ui.Scene.toImage]，了解关于返回图像的更多信息。

### toImageSync

```dart
ui.Image toImageSync({double pixelRatio = 1.0})
```

同步捕获此渲染对象及其子级当前状态的图像。

返回的 [ui.Image] 包含未压缩的原始 RGBA 字节，尺寸为该渲染对象的尺寸乘以 [pixelRatio]。

要使用 [toImageSync]，该渲染对象必须已经历过绘制阶段（即 [debugNeedsPaint] 必须为 false）。

[pixelRatio] 描述了逻辑像素与输出图像尺寸之间的缩放比例。它与设备的 [dart:ui.FlutterView.devicePixelRatio] 无关，因此指定 1.0（默认值）会让逻辑像素与输出图像中的像素之间形成 1:1 的映射。

此 API 的功能与 [toImage] 类似，区别在于栅格化会在光栅线程上立即开始，图像会在栅格化完成之前就被返回。

{@tool snippet}

以下示例展示了如何从 `RepaintBoundary` 上的 `GlobalKey` 生成一个图像句柄：

```dart
class ImageCaptureHome extends StatefulWidget {
  const ImageCaptureHome({super.key});

  @override
  State<ImageCaptureHome> createState() => _ImageCaptureHomeState();
}

class _ImageCaptureHomeState extends State<ImageCaptureHome> {
  GlobalKey globalKey = GlobalKey();

  void _captureImage() {
    final RenderRepaintBoundary boundary = globalKey.currentContext!.findRenderObject()! as RenderRepaintBoundary;
    final ui.Image image = boundary.toImageSync();
    print('Image dimensions: ${image.width}x${image.height}');
  }

  @override
  Widget build(BuildContext context) {
    return RepaintBoundary(
      key: globalKey,
      child: Center(
        child: TextButton(
          onPressed: _captureImage,
          child: const Text('Hello World', textDirection: TextDirection.ltr),
        ),
      ),
    );
  }
}
```

{@end-tool}

另请参阅：

- [OffsetLayer.toImageSync]，图层层面的类似 API。
- [dart:ui.Scene.toImageSync]，了解关于返回图像的更多信息。
