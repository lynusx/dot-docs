---
title: FrameData
slug: FrameData-class
---

每个 Flutter 帧上可用的附加数据。

另请参阅：

- [Window.frameData] 和 [PlatformDispatcher.frameData]，暴露当前帧的帧数据。
- [PlatformDispatcher.onFrameDataChanged]，当某个窗口的帧数据发生变化时通知监听方。

## 实例属性

### frameNumber

当前帧的编号。

此数字单调递增，但不一定从某个特定值开始。

如果未提供，默认为 -1。
