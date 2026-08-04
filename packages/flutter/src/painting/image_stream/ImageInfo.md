---
title: ImageInfo
slug: ImageInfo-class
---

A [dart:ui.Image] object with its corresponding scale.

ImageInfo objects are used by [ImageStream] objects to represent the actual data of the image once it has been obtained.

The disposing contract for [ImageInfo] (as well as for [ui.Image]) is different from traditional one, where an object should dispose a member if the object created the member. Instead, the disposal contract is as follows:

- [ImageInfo] disposes [image], even if it is received as a constructor argument.
- [ImageInfo] is expected to be disposed not by the object, that created it, but by the object that owns reference to it.
- It is expected that only one object owns reference to [ImageInfo] object.

Safety tips:

- To share the [ImageInfo] or [ui.Image] between objects, use the [clone] method, which will not clone the entire underlying image, but only reference to it and information about it.
- After passing a [ui.Image] or [ImageInfo] reference to another object, release the reference.

## 构造函数

### new

```dart
ImageInfo({required ui.Image image, double scale = 1.0, String? debugLabel})
```

Creates an [ImageInfo] object for the given [image] and [scale].

The [debugLabel] may be used to identify the source of this image.

See details for disposing contract in the class description.

## 实例属性

### debugLabel
A string used for debugging purposes to identify the source of this image.

### image
The raw image pixels.

This is the object to pass to the [Canvas.drawImage], [Canvas.drawImageRect], or [Canvas.drawImageNine] methods when painting the image.

### scale
The linear scale factor for drawing this image at its intended size.

The scale factor applies to the width and the height.

{@template flutter.painting.imageInfo.scale}
For example, if this is 2.0, it means that there are four image pixels for every one logical pixel, and the image's actual width and height (as given by the [dart:ui.Image.width] and [dart:ui.Image.height] properties) are double the height and width that should be used when painting the image (e.g. in the arguments given to [Canvas.drawImage]).
{@endtemplate}

### sizeBytes
no setter
The size of raw image pixels in bytes.

## 实例方法

### clone

```dart
ImageInfo clone()
```

Creates an [ImageInfo] with a cloned [image].

This method must be used in cases where a client holding an [ImageInfo] needs to share the image info object with another client and will still need to access the underlying image data at some later point, e.g. to share it again with another client.

See details for disposing contract in the class description.

See also:

- [ui.Image.clone], which describes how and why to clone images.

### dispose

```dart
void dispose()
```

Disposes of this object.

Once this method has been called, the object should not be used anymore, and no clones of it or the image it contains can be made.

### isCloneOf

```dart
bool isCloneOf(ImageInfo other)
```

Whether this [ImageInfo] is a [clone] of the `other`.

This method is a convenience wrapper for [ui.Image.isCloneOf], and is useful for clients that are trying to determine whether new layout or painting logic is required when receiving a new image reference.

{@tool snippet}

The following sample shows how to appropriately check whether the [ImageInfo] reference refers to new image data or not (in this case in a setter).

```dart
ImageInfo? get imageInfo => _imageInfo;
ImageInfo? _imageInfo;
set imageInfo (ImageInfo? value) {
  // If the image reference is exactly the same, do nothing.
  if (value == _imageInfo) {
    return;
  }
  // If it is a clone of the current reference, we must dispose of it and
  // can do so immediately. Since the underlying image has not changed,
  // We don't have any additional work to do here.
  if (value != null && _imageInfo != null && value.isCloneOf(_imageInfo!)) {
    value.dispose();
    return;
  }
  // It is a new image. Dispose of the old one and take a reference
  // to the new one.
  _imageInfo?.dispose();
  _imageInfo = value;
  // Perform work to determine size, paint the image, etc.
  // ...
}
```
{@end-tool}

