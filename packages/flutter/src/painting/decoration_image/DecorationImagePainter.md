---
title: DecorationImagePainter
slug: DecorationImagePainter-class
---

[DecorationImage] 的绘制器。

要获取绘制器，请调用 [DecorationImage.createPainter]。

要进行绘制，请调用 [paint]。若图像需要重新绘制（例如因为它是动画，或因为首次调用 [paint] 方法时它尚未加载完成），则会触发传给 [DecorationImage.createPainter] 的 `onChanged` 回调。

当此对象不再需要时，应使用 [dispose] 方法释放它。

## 实例方法

### dispose

```dart
void dispose()
```

释放此绘制器所使用的资源。

每当不再需要此绘制器时，都应调用此方法。

调用此方法后，该对象将不再可用。

### paint

```dart
void paint(
  Canvas canvas,
  Rect rect,
  Path? clipPath,
  ImageConfiguration configuration, {
  double blend = 1.0,
  BlendMode blendMode = BlendMode.srcOver,
})
```

将图像绘制到给定的画布上。

图像绘制在 `rect` 参数指定的位置和大小处。

若提供了 `clipPath`，图像会按其裁剪。

`configuration` 对象用于解析图像（例如选取特定分辨率的素材），并用于实现 [DecorationImage.matchTextDirection] 功能。

若图像需要重新绘制（例如因为它是动画，或因为首次调用此方法时它尚未加载完成），则会触发传给 [DecorationImage.createPainter] 的 `onChanged` 回调。

`blend` 参数指定了由于此图像与另一图像混合而应用于该图像的不透明度。可以指定 `blendMode` 参数来覆盖 [DecorationImagePainter] 默认的 [BlendMode] 行为。若这是首个或唯一参与混合的图像，通常将其设为 [BlendMode.srcOver]；若它要与下方的图像混合，则通常设为 [BlendMode.plus]。
