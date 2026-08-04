---
title: Codec
slug: Codec-class
---

A handle to an image codec.

This class is created by the engine, and should not be instantiated or extended directly.

To obtain an instance of the [Codec] interface, see [instantiateImageCodec].

## 实例属性

### frameCount
no setter
Number of frames in this image.

### repetitionCount
no setter
Number of times to repeat the animation.

- 0 when the animation should be played once.
- -1 for infinity repetitions.

## 实例方法

### dispose

```dart
void dispose()
```

Release the resources used by this object. The object is no longer usable after this method is called.

This can't be a leaf call because the native function calls Dart API (Dart_SetNativeInstanceField).

### getNextFrame

```dart
Future<FrameInfo> getNextFrame()
```

Fetches the next animation frame.

Wraps back to the first frame after returning the last frame.

The returned future can complete with an error if the decoding has failed.

The caller of this method is responsible for disposing the [FrameInfo.image] on the returned object.

