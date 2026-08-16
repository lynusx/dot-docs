---
title: ImageStream
slug: ImageStream-class
---

图像资源的一个句柄。

ImageStream 表示一个 [dart:ui.Image] 对象及其缩放比例的句柄（两者共同由一个 [ImageInfo] 对象表示）。底层图像对象可能随时间变化，原因可能是图像正在播放动画，也可能是底层图像资源被修改了。

ImageStream 对象也可以表示尚未加载完成的图像。

ImageStream 对象由 [ImageStreamCompleter] 对象提供支持。

在至少添加过一个监听器之后，[ImageCache] 会认为图像处于活跃状态，直到监听器数量降为零为止。用于追踪这一信息的方法是 [ImageStreamCompleter.addOnLastListenerRemovedCallback]。

另请参阅：

- [ImageProvider]，其中有一个示例展示了在 [Widget] 中使用 [ImageStream] 的方式。

## 构造函数

### new

```dart
ImageStream()
```

创建一个初始未绑定的图像流。

一旦有可用的 [ImageStreamCompleter]，请调用 [setCompleter]。

## 实例属性

### completer

无设置器
已分配给此图像流的 completer。

通常无需直接处理该 completer。

### key

无设置器
返回一个对象，可用 `==` 判断此 [ImageStream] 与另一个 [ImageStream] 是否共享相同的监听器列表。

在对一个新的、但可能等价的 [ImageProvider] 调用 [ImageProvider.resolve] 之后，可用它来避免重新注销并重新注册监听器。

该键在对象生命周期内可能改变一次。改变发生时，键会从与其他 [ImageStream] 的键不同，变为可能与其他键相同。发生这种变化时不会发送任何通知。

## 实例方法

### addListener

```dart
void addListener(ImageStreamListener listener)
```

添加一个监听器回调，每当有新的具体 [ImageInfo] 对象可用时都会调用它。如果具体的图像已经可用，此对象将同步调用该监听器。

如果所分配的 [completer] 在其生命周期内完成多张图像，此监听器将被多次触发。

{@template flutter.painting.imageStream.addListener}
系统会向监听器传入一个标志，指示本次调用是否为同步调用。如果该监听器是在渲染对象的绘制函数内添加的，可利用这个标志来避免在绘制过程中调用 [RenderObject.markNeedsPaint]。

如果同一个 `listener` 被重复注册 N 次，那么图像流完成时（无论是因为新图像可用还是因为发生了错误），它将被调用 N 次。同样，要移除该监听器的所有实例，也需要调用 [removeListener] N 次。

当 `listener` 接收到一个 [ImageInfo] 对象时，该 `listener` 有责任销毁 [ImageInfo.image]。
{@endtemplate}

### removeListener

```dart
void removeListener(ImageStreamListener listener)
```

停止监听此流所属 [ImageStreamCompleter] 的事件。

如果 [listener] 被添加过多次，此方法只会移除该监听器的*第一个*实例。

### setCompleter

```dart
void setCompleter(ImageStreamCompleter value)
```

为此 [ImageStream] 分配一个特定的 [ImageStreamCompleter]。

这通常由创建该 [ImageStream] 的 [ImageProvider] 自动完成。

每个流只能调用此方法一次。要让一个 [ImageStream] 随时间表示多张图像，需要为它分配一个能依次完成多张图像的 completer。
