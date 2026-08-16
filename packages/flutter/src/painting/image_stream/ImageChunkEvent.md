---
title: ImageChunkEvent
slug: ImageChunkEvent-class
---

图像字节增量加载过程的一次不可变通知。

在图像加载期间（例如从磁盘或通过网络加载），区块事件表示加载进度通知。

另请参阅：

- [ImageChunkListener]，调用方通过它接收这些事件的通知。

## 构造函数

### new

```dart
const ImageChunkEvent({
  required int cumulativeBytesLoaded,
  required int? expectedTotalBytes,
})
```

创建一个新的区块事件。

## 实例属性

### cumulativeBytesLoaded

截至目前，已通过网络接收的字节数。

### expectedTotalBytes

完成图像加载所需接收的预期字节数。

由于加载图像所需的字节可能经过压缩，此值不一定等于图像的预期*大小*（以字节为单位）。

如果该数量事先未知，此值将为 null。

当此值为 null 时，区块事件仍可用于表明数据正在加载（以及加载了多少），但无法表示加载完成的百分比。
