---
title: FrameInfo
slug: FrameInfo-class
---

动画中单帧的信息。

要获取 [FrameInfo] 接口的实例，参阅 [Codec.getNextFrame]。

此类实例的接收方负责对 [image] 调用 [Image.dispose]。要将该图像与其他感兴趣的对象共享，请使用 [Image.clone]。如果将 [FrameInfo] 对象本身传给另一个方法或对象，该方法或对象必须假定自己负责在用完后释放该图像，而传递方在此之后不得再访问该 [image]。

例如，下面的代码示例是错误的：

```dart
/// BAD
Future<void> nextFrameRoutine(ui.Codec codec) async {
  final ui.FrameInfo frameInfo = await codec.getNextFrame();
  _cacheImage(frameInfo);
  // ERROR - _cacheImage is now responsible for disposing the image, and
  // the image may not be available any more for this drawing routine.
  _drawImage(frameInfo);
  // ERROR again - the previous methods might or might not have created
  // handles to the image.
  frameInfo.image.dispose();
}
```

正确的用法是：

```dart
/// GOOD
Future<void> nextFrameRoutine(ui.Codec codec) async {
  final ui.FrameInfo frameInfo = await codec.getNextFrame();
  _cacheImage(frameInfo.image.clone(), frameInfo.duration);
  _drawImage(frameInfo.image.clone(), frameInfo.duration);
  // This method is done with its handle, and has passed handles to its
  // clients already.
  // The image will live until those clients dispose of their handles, and
  // this one must not be disposed since it will not be used again.
  frameInfo.image.dispose();
}
```

## 构造函数

### _

```dart
FrameInfo._({required Duration duration, required Image image})
```

此类由引擎创建，不应直接实例化或继承。

要获取 [FrameInfo] 接口的实例，参阅 [Codec.getNextFrame]。

## 实例属性

### duration

此帧应显示的时长。

时长为零表示该帧应无限期显示。

### image

此帧对应的 [Image] 对象。

此对象必须由该帧信息的接收方负责释放。

要将此图像与其他感兴趣的对象共享，请使用 [Image.clone]。
