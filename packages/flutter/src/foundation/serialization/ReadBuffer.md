---
title: ReadBuffer
slug: ReadBuffer-class
---

Read-only buffer for reading sequentially from a [ByteData] instance.

The byte order used is [Endian.host] throughout.

## 构造函数

### new

```dart
ReadBuffer(ByteData data)
```

Creates a [ReadBuffer] for reading from the specified [data].

## 实例属性

### data
The underlying data being read.

### hasRemaining
no setter
Whether the buffer has data remaining to read.

## 实例方法

### getFloat32List

```dart
Float32List getFloat32List(int length)
```

Reads the given number of Float32s from the buffer.

### getFloat64

```dart
double getFloat64({Endian? endian})
```

Reads a Float64 from the buffer.

### getFloat64List

```dart
Float64List getFloat64List(int length)
```

Reads the given number of Float64s from the buffer.

### getInt32

```dart
int getInt32({Endian? endian})
```

Reads an Int32 from the buffer.

### getInt32List

```dart
Int32List getInt32List(int length)
```

Reads the given number of Int32s from the buffer.

### getInt64

```dart
int getInt64({Endian? endian})
```

Reads an Int64 from the buffer.

### getInt64List

```dart
Int64List getInt64List(int length)
```

Reads the given number of Int64s from the buffer.

### getUint16

```dart
int getUint16({Endian? endian})
```

Reads a Uint16 from the buffer.

### getUint32

```dart
int getUint32({Endian? endian})
```

Reads a Uint32 from the buffer.

### getUint8

```dart
int getUint8()
```

Reads a Uint8 from the buffer.

### getUint8List

```dart
Uint8List getUint8List(int length)
```

Reads the given number of Uint8s from the buffer.

