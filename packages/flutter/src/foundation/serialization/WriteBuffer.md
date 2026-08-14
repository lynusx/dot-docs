---
title: WriteBuffer
slug: WriteBuffer-class
---

只写缓冲区，用于增量构建一个 [ByteData] 实例。

一个 WriteBuffer 实例只能使用一次。尝试复用会导致抛出 [StateError]。

全程使用 [Endian.host] 字节序。

## 构造函数

### new

```dart
WriteBuffer({int startCapacity = 8})
```

创建一个用于增量构建 [ByteData] 实例的接口。

[startCapacity] 决定 [WriteBuffer] 的起始容量（以字节为单位）。该值越接近实际使用的大小，性能越好。

## 实例方法

### done

```dart
ByteData done()
```

完成构建，并返回已写入的 [ByteData]。

### putFloat32List

```dart
void putFloat32List(Float32List list)
```

将 [Float32List] 中的所有值写入缓冲区。

### putFloat64

```dart
void putFloat64(double value, {Endian? endian})
```

将一个 Float64 写入缓冲区。

### putFloat64List

```dart
void putFloat64List(Float64List list)
```

将 [Float64List] 中的所有值写入缓冲区。

### putInt32

```dart
void putInt32(int value, {Endian? endian})
```

将一个 Int32 写入缓冲区。

### putInt32List

```dart
void putInt32List(Int32List list)
```

将 [Int32List] 中的所有值写入缓冲区。

### putInt64

```dart
void putInt64(int value, {Endian? endian})
```

将一个 Int64 写入缓冲区。

### putInt64List

```dart
void putInt64List(Int64List list)
```

将 [Int64List] 中的所有值写入缓冲区。

### putUint16

```dart
void putUint16(int value, {Endian? endian})
```

将一个 Uint16 写入缓冲区。

### putUint32

```dart
void putUint32(int value, {Endian? endian})
```

将一个 Uint32 写入缓冲区。

### putUint8

```dart
void putUint8(int byte)
```

将一个 Uint8 写入缓冲区。

### putUint8List

```dart
void putUint8List(Uint8List list)
```

将 [Uint8List] 中的所有值写入缓冲区。
