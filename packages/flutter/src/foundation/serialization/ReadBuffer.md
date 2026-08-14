---
title: ReadBuffer
slug: ReadBuffer-class
---

只读缓冲区，用于从 [ByteData] 实例中顺序读取数据。

全程使用 [Endian.host] 字节序。

## 构造函数

### new

```dart
ReadBuffer(ByteData data)
```

创建一个从指定的 [data] 中读取数据的 [ReadBuffer]。

## 实例属性

### data

被读取的底层数据。

### hasRemaining

no setter
缓冲区是否还有剩余数据可读。

## 实例方法

### getFloat32List

```dart
Float32List getFloat32List(int length)
```

从缓冲区读取指定数量的 Float32。

### getFloat64

```dart
double getFloat64({Endian? endian})
```

从缓冲区读取一个 Float64。

### getFloat64List

```dart
Float64List getFloat64List(int length)
```

从缓冲区读取指定数量的 Float64。

### getInt32

```dart
int getInt32({Endian? endian})
```

从缓冲区读取一个 Int32。

### getInt32List

```dart
Int32List getInt32List(int length)
```

从缓冲区读取指定数量的 Int32。

### getInt64

```dart
int getInt64({Endian? endian})
```

从缓冲区读取一个 Int64。

### getInt64List

```dart
Int64List getInt64List(int length)
```

从缓冲区读取指定数量的 Int64。

### getUint16

```dart
int getUint16({Endian? endian})
```

从缓冲区读取一个 Uint16。

### getUint32

```dart
int getUint32({Endian? endian})
```

从缓冲区读取一个 Uint32。

### getUint8

```dart
int getUint8()
```

从缓冲区读取一个 Uint8。

### getUint8List

```dart
Uint8List getUint8List(int length)
```

从缓冲区读取指定数量的 Uint8。
