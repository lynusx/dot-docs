---
title: Scene
slug: Scene-class
---

An opaque object representing a composited scene.

To create a Scene object, use a [SceneBuilder].

Scene objects can be displayed on the screen using the [FlutterView.render] method.

## 实例方法

### dispose

```dart
void dispose()
```

Releases the resources used by this scene.

After calling this function, the scene is cannot be used further.

This can't be a leaf call because the native function calls Dart API (Dart_SetNativeInstanceField).

### toImage

```dart
Future<Image> toImage(int width, int height)
```

Creates a raster image representation of the current state of the scene.

This is a slow operation that is performed on a background thread.

Callers must dispose the [Image] when they are done with it. If the result will be shared with other methods or classes, [Image.clone] should be used and each handle created must be disposed.

### toImageSync

```dart
Image toImageSync(int width, int height)
```

Synchronously creates a handle to an image from this scene.

{@macro dart.ui.painting.Picture.toImageSync}

