---
title: Codec
slug: Codec-class
---

图像编解码器的一个句柄。

此类由引擎创建，不应直接实例化或继承。

要获取 [Codec] 接口的实例，参阅 [instantiateImageCodec]。

## 实例属性

### frameCount

无设置器（no setter）
此图像的帧数。

### repetitionCount

无设置器（no setter）
动画重复播放的次数。

- 0 表示动画只播放一次。
- -1 表示无限循环。

## 实例方法

### dispose

```dart
void dispose()
```

释放此对象占用的资源。调用此方法后，该对象将无法继续使用。

由于该原生函数会调用 Dart API（`Dart_SetNativeInstanceField`），因此不能是叶子调用。

### getNextFrame

```dart
Future<FrameInfo> getNextFrame()
```

获取下一个动画帧。

返回最后一帧之后会回到第一帧。

如果解码失败，返回的 future 可能以错误结束。

此方法的调用方负责释放返回对象上的 [FrameInfo.image]。
