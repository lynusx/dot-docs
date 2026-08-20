---
title: TransferableTypedData
slug: TransferableTypedData-class
---

一个可高效传递的字节值序列。

[TransferableTypedData] 由若干字节创建而成，创建耗时与字节数成正比。

[TransferableTypedData] 可以在 `Isolate` 之间移动，因此通过发送端口传递它只需要常数时间。

以这种方式发送后，本地的可传递对象将无法再被具体化（materialize），此后接收方的对象成为具体化数据的唯一方式。

## 构造函数

### fromList

```dart
TransferableTypedData.fromList(List<TypedData> list)
```

创建一个新的 [TransferableTypedData]，包含 [list] 中的字节。

必须能够将这些字节创建为单个 [Uint8List]，因此如果字节数超出了该平台单个 [Uint8List] 所允许的上限，创建将会失败。

## 实例方法

### materialize

```dart
ByteBuffer materialize()
```

创建一个新的 [ByteBuffer]，包含存储在此 [TransferableTypedData] 中的字节。

[TransferableTypedData] 是一种跨 `Isolate` 的一次性资源。此方法在同一份底层可传递字节上不能被调用超过一次，即使这些调用发生在不同的 `Isolate` 中也是如此。
