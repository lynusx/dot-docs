---
title: MultiFrameImageStreamCompleter
slug: MultiFrameImageStreamCompleter-class
---

管理图像各帧的解码与调度。

只有在流上存在已注册的监听器（通过 [addListener] 注册）时，才会生成新的帧。

此类处理两种类型的帧：

- 图像帧——动图的图像帧。
- 应用帧——Flutter 引擎为显示应用图形界面而向屏幕绘制的帧。

对于单帧图像，流只会完成一次。

对于动图，此类会提前解码下一个图像帧，并在图像帧时长过去后调度的第一个应用帧上，通知监听器新的一帧已就绪。

只从已调度的应用帧中调度新的定时器，可以确保当应用不可见时暂停动画（因为此时不会再调度新的应用帧）。

参见以下时间线示例：

| 时间 | 事件 | 备注 | |------|--------------------------------------------|---------------------------| | t1 | 已调度应用帧（推送图像帧 A） | | | t2 | 已调度应用帧 | | | t3 | 已调度应用帧 | | | t4 | 图像帧 B 解码完成 | | | t5 | 已调度应用帧 | t5 - t1 < frameB_duration | | t6 | 已调度应用帧（推送图像帧 B） | t6 - t1 > frameB_duration |

## 构造函数

### new

```dart
MultiFrameImageStreamCompleter({
  required Future<ui.Codec> codec,
  required double scale,
  String? debugLabel,
  Stream<ImageChunkEvent>? chunkEvents,
  InformationCollector? informationCollector,
})
```

创建一个图像流 completer。

一旦编解码器就绪，立即开始解码第一个图像帧。

`codec` 参数是一个已初始化的 [ui.Codec] 的 Future，将用于解码图像。此 completer 会取得所传入 `codec` 的所有权，并在不再需要它时将其销毁。

`scale` 参数是按预期尺寸绘制此图像各帧时使用的线性缩放系数。

`tag` 参数会被传给所创建的 [ImageInfo] 对象，以帮助标识图像的来源。

`chunkEvents` 参数是一个可选的流，用于通知图像的加载进度。如果提供了此流，该流产生的事件将被传递给已注册的 [ImageChunkListener]（参见 [addListener]）。
