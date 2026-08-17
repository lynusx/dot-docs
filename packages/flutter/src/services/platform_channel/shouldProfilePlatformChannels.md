---
title: shouldProfilePlatformChannels
slug: shouldProfilePlatformChannels-function
---

```dart
bool shouldProfilePlatformChannels()
```

对 Platform Channel 的使用情况进行性能分析并打印统计信息。

当此值为 true 时，会定期将 Platform Channel 使用情况的统计信息打印到控制台，Timeline 事件也会显示发送和接收一条消息之间的耗时（不包括编码和解码时间）。

统计信息包括传输的总字节数，以及在最近一个统计周期内每次调用的平均字节数。"Up" 表示从 Flutter 到宿主平台的方向，"down" 表示从宿主平台到 Flutter 的方向。

