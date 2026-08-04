---
title: WriteBuffer
slug: WriteBuffer-class
---

Write-only buffer for incrementally building a [ByteData] instance.

A WriteBuffer instance can be used only once. Attempts to reuse will result in [StateError]s being thrown.

The byte order used is [Endian.host] throughout.

## 构造函数

### new

```dart
WriteBuffer({int startCapacity = 8})
```

Creates an interface for incrementally building a [ByteData] instance.

[startCapacity] determines the start size of the [WriteBuffer] in bytes. The closer that value is to the real size used, the better the performance.

## 实例方法

### done

```dart
ByteData done()
```

Finalize and return the written [ByteData].

### putFloat32List

```dart
void putFloat32List(Float32List list)
```

Write all the values from a [Float32List] into the buffer.

### putFloat64

```dart
void putFloat64(double value, {Endian? endian})
```

Write an Float64 into the buffer.

### putFloat64List

```dart
void putFloat64List(Float64List list)
```

Write all the values from a [Float64List] into the buffer.

### putInt32

```dart
void putInt32(int value, {Endian? endian})
```

Write an Int32 into the buffer.

### putInt32List

```dart
void putInt32List(Int32List list)
```

Write all the values from an [Int32List] into the buffer.

### putInt64

```dart
void putInt64(int value, {Endian? endian})
```

Write an Int64 into the buffer.

### putInt64List

```dart
void putInt64List(Int64List list)
```

Write all the values from an [Int64List] into the buffer.

### putUint16

```dart
void putUint16(int value, {Endian? endian})
```

Write a Uint16 into the buffer.

### putUint32

```dart
void putUint32(int value, {Endian? endian})
```

Write a Uint32 into the buffer.

### putUint8

```dart
void putUint8(int byte)
```

Write a Uint8 into the buffer.

### putUint8List

```dart
void putUint8List(Uint8List list)
```

Write all the values from a [Uint8List] into the buffer.

