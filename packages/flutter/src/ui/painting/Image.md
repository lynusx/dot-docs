---
title: Image
slug: Image-class
---

Opaque handle to raw decoded image data (pixels).

To obtain an [Image] object, use the [ImageDescriptor] API.

To draw an [Image], use one of the methods on the [Canvas] class, such as [Canvas.drawImage].

A class or method that receives an image object must call [dispose] on the handle when it is no longer needed. To create a shareable reference to the underlying image, call [clone]. The method or object that receives the new instance will then be responsible for disposing it, and the underlying image itself will be disposed when all outstanding handles are disposed.

If `dart:ui` passes an `Image` object and the recipient wishes to share that handle with other callers, [clone] must be called _before_ [dispose]. A handle that has been disposed cannot create new handles anymore.

See also:

- [Image](https://api.flutter.dev/flutter/widgets/Image-class.html), the class in the [widgets] library.
- [ImageDescriptor], which allows reading information about the image and creating a codec to decode it.
- [instantiateImageCodec], a utility method that wraps [ImageDescriptor].

## 静态属性

### onCreate
A callback that is invoked to report an image creation.

It's preferred to use [MemoryAllocations] in flutter/foundation.dart than to use [onCreate] directly because [MemoryAllocations] allows multiple callbacks.

### onDispose
A callback that is invoked to report the image disposal.

It's preferred to use [MemoryAllocations] in flutter/foundation.dart than to use [onDispose] directly because [MemoryAllocations] allows multiple callbacks.

## 实例属性

### colorSpace
no setter
The color space that is used by the [Image]'s colors.

This value is a consequence of how the [Image] has been created.  For example, loading a PNG that is in the Display P3 color space will result in a [ColorSpace.extendedSRGB] image.

On rendering backends that don't support wide gamut colors (anything but iOS impeller), wide gamut images will still report [ColorSpace.sRGB] if rendering wide gamut colors isn't supported.

### debugDisposed
no setter
Whether this reference to the underlying image is [dispose]d.

This only returns a valid value if asserts are enabled, and must not be used otherwise.

### height
The number of image pixels along the image's vertical axis.

### width
The number of image pixels along the image's horizontal axis.

## 实例方法

### clone

```dart
Image clone()
```

Creates a disposable handle to this image.

Holders of an [Image] must dispose of the image when they no longer need to access it or draw it. However, once the underlying image is disposed, it is no longer possible to use it. If a holder of an image needs to share access to that image with another object or method, [clone] creates a duplicate handle. The underlying image will only be disposed once all outstanding handles are disposed. This allows for safe sharing of image references while still disposing of the underlying resources when all consumers are finished.

It is safe to pass an [Image] handle to another object or method if the current holder no longer needs it.

To check whether two [Image] references are referring to the same underlying image memory, use [isCloneOf] rather than the equality operator or [identical].

The following example demonstrates valid usage.

```dart
import 'dart:async';
import 'dart:typed_data';
import 'dart:ui';

Future<Image> _loadImage(int width, int height) {
  final Completer<Image> completer = Completer<Image>();
  decodeImageFromPixels(
    Uint8List.fromList(List<int>.filled(width * height * 4, 0xFF)),
    width,
    height,
    PixelFormat.rgba8888,
    // Don't worry about disposing or cloning this image - responsibility
    // is transferred to the caller, and that is safe since this method
    // will not touch it again.
    (Image image) => completer.complete(image),
  );
  return completer.future;
}

Future<void> main() async {
  final Image image = await _loadImage(5, 5);
  // Make sure to clone the image, because MyHolder might dispose it
  // and we need to access it again.
  final MyImageHolder holder = MyImageHolder(image.clone());
  final MyImageHolder holder2 = MyImageHolder(image.clone());
  // Now we dispose it because we won't need it again.
  image.dispose();

  final PictureRecorder recorder = PictureRecorder();
  final Canvas canvas = Canvas(recorder);

  holder.draw(canvas);
  holder.dispose();

  canvas.translate(50, 50);
  holder2.draw(canvas);
  holder2.dispose();
}

class MyImageHolder {
  MyImageHolder(this.image);

  final Image image;

  void draw(Canvas canvas) {
    canvas.drawImage(image, Offset.zero, Paint());
  }

  void dispose() => image.dispose();
}
```

The returned object behaves identically to this image. Calling [dispose] on it will only dispose the underlying native resources if it is the last remaining handle.

### debugGetOpenHandleStackTraces

```dart
List<StackTrace>? debugGetOpenHandleStackTraces()
```

If asserts are enabled, returns the [StackTrace]s of each open handle from [clone], in creation order.

If asserts are disabled, this method always returns null.

### dispose

```dart
void dispose()
```

Release this handle's claim on the underlying Image. This handle is no longer usable after this method is called.

Once all outstanding handles have been disposed, the underlying image will be disposed as well.

In debug mode, [debugGetOpenHandleStackTraces] will return a list of [StackTrace] objects from all open handles' creation points. This is useful when trying to determine what parts of the program are keeping an image resident in memory.

### isCloneOf

```dart
bool isCloneOf(Image other)
```

Returns true if `other` is a [clone] of this and thus shares the same underlying image memory, even if this or `other` is [dispose]d.

This method may return false for two images that were decoded from the same underlying asset, if they are not sharing the same memory. For example, if the same file is decoded using [instantiateImageCodec] twice, or the same bytes are decoded using [decodeImageFromPixels] twice, there will be two distinct [Image]s that render the same but do not share underlying memory, and so will not be treated as clones of each other.

### toByteData

```dart
Future<ByteData?> toByteData({
  ImageByteFormat format = ImageByteFormat.rawRgba,
})
```

Converts the [Image] object into a byte array.

The [format] argument specifies the format in which the bytes will be returned.

Using [ImageByteFormat.rawRgba] on an image in the color space [ColorSpace.extendedSRGB] will result in the gamut being squished to fit into the sRGB gamut, resulting in the loss of wide-gamut colors.

Returns a future that completes with the binary image data or an error if encoding fails.

