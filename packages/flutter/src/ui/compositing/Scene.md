---
title: Scene
slug: Scene-class
---

表示一个已合成场景的不透明对象。

要创建一个 Scene 对象，请使用 [SceneBuilder]。

可以使用 [FlutterView.render] 方法在屏幕上显示 Scene 对象。

## 实例方法

### dispose

```dart
void dispose()
```

释放此场景所占用的资源。

调用此函数后，该场景将无法继续使用。

由于该原生函数会调用 Dart API（`Dart_SetNativeInstanceField`），因此不能是叶子调用。

### toImage

```dart
Future<Image> toImage(int width, int height)
```

创建当前场景状态的一份栅格图像表示。

这是一个耗时较长的操作，在后台线程上执行。

调用方在用完 [Image] 后必须将其释放（dispose）。如果结果会与其他方法或类共享，应使用 [Image.clone]，并且创建的每个句柄都必须单独释放。

### toImageSync

```dart
Image toImageSync(int width, int height)
```

同步创建此场景图像的一个句柄。

{@macro dart.ui.painting.Picture.toImageSync}
