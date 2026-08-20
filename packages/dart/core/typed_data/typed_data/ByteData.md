---
title: ByteData
slug: ByteData-class
---

一个定长的、可随机访问的字节序列，同时也支持随机、非对齐地访问这些字节所表示的定宽整数和浮点数。

`ByteData` 可用于从外部数据源（如网络或文件系统）打包与解包数据，并能比普通的 [List] 实现更高效地处理大量数值数据。`ByteData` 无需对象头，因而可以节省空间；也无需复制数据，因而可以节省时间。

如果数据以字节形式传入，可以通过共享同一缓冲区将其转换为 `ByteData`。

```dart
Uint8List bytes = ...;
var blob = ByteData.sublistView(bytes);
if (blob.getUint32(0, Endian.little) == 0x04034b50) { // Zip 文件标记
  ...
}
```

此外，`ByteData` 还可用于有意地将某种算术类型的字节重新解释为另一种类型。例如，下面的代码片段确定了一个 32 位浮点数（大端存储）的字节所表示的 32 位有符号整数是什么：

```dart
var bdata = ByteData(8);
bdata.setFloat32(0, 3.04);
int huh = bdata.getInt32(0); // 0x40428f5c
```

如果某个类尝试继承或实现 `ByteData`，则会产生编译时错误。

## 构造函数

### new

```dart
ByteData(int length)
```

创建一个指定长度（以元素为单位）的 [ByteData]，其所有字节初始值均为 0。

### sublistView

```dart
ByteData.sublistView(TypedData data, [int start = 0, int? end])
```

为 [data] 的某个元素范围创建一个 [ByteData] 视图。

为 `data.buffer` 中对应 [data] 从 [start] 到 [end] 之间元素的范围创建一个视图。如果 [data] 是类型化数据列表（如 [Uint16List]），则该视图作用于索引从 [start] 到 [end] 的这些元素所占的字节；如果 [data] 是 [ByteData]，则将其视为字节列表处理。

如果提供了 [start] 和 [end]，则二者必须满足

0 &le; `start` &le; `end` &le; _elementCount_

其中 _elementCount_ 是 [data] 中的元素个数，对于类型化数据列表，该值与 [List.length] 相同。

如果省略，[start] 默认值为 0，[end] 默认值为 _elementCount_。

### view

```dart
ByteData.view(ByteBuffer buffer, [int offsetInBytes = 0, int? length])
```

创建 [buffer] 中指定区域的 [ByteData] _视图_。

对 [ByteData] 所做的更改会反映到字节缓冲区中，反之亦然。如果未指定该区域的 [offsetInBytes] 索引，则默认值为 0（即字节缓冲区中的第一个字节）；如果未提供长度，则该视图将延伸到字节缓冲区的末尾。

[offsetInBytes] 和 [length] 都不能为负数，并且 [offsetInBytes] + [length] 必须小于或等于 [buffer] 的长度。

请注意，从 [TypedData] 列表或字节数据创建视图时，该列表或字节数据本身可能就是某个更大缓冲区上的一个视图，且其 [TypedData.offsetInBytes] 大于 0。仅仅执行 `ByteData.view(other.buffer, 0, count)` 可能无法指向你想要的字节。此时你可能需要改为：

```dart
ByteData.view(other.buffer, other.offsetInBytes, count)
```

或者，也可以使用 [ByteData.sublistView]，它已经包含了这一计算：

```dart
ByteData.sublistView(other, 0, count);
```

（第三个参数是结束索引而不是长度，所以如果起始位置大于 0，也不需要相应地减少 count）。

## 实例方法

### asUnmodifiableView

```dart
ByteData asUnmodifiableView()
```

此 [ByteData] 的只读视图。

### getFloat32

```dart
double getFloat32(int byteOffset, [Endian endian = Endian.big])
```

此对象中从指定 [byteOffset] 开始的 4 个字节所表示的浮点数，采用 IEEE 754 单精度二进制浮点数格式（binary32）。

[byteOffset] 不能为负数，并且 `byteOffset + 4` 必须小于或等于此对象的长度。

### getFloat64

```dart
double getFloat64(int byteOffset, [Endian endian = Endian.big])
```

此对象中从指定 [byteOffset] 开始的 8 个字节所表示的浮点数，采用 IEEE 754 双精度二进制浮点数格式（binary64）。

[byteOffset] 不能为负数，并且 `byteOffset + 8` 必须小于或等于此对象的长度。

### getInt16

```dart
int getInt16(int byteOffset, [Endian endian = Endian.big])
```

此对象中从指定 [byteOffset] 开始的 2 个字节以二进制补码形式所表示的（可能为负的）整数。

返回值的范围为 -2<sup>15</sup> 至 2<sup>15</sup> - 1（含两端）。

[byteOffset] 不能为负数，并且 `byteOffset + 2` 必须小于或等于此对象的长度。

### getInt32

```dart
int getInt32(int byteOffset, [Endian endian = Endian.big])
```

此对象中从指定 [byteOffset] 开始的 4 个字节以二进制补码形式所表示的（可能为负的）整数。

返回值的范围为 -2<sup>31</sup> 至 2<sup>31</sup> - 1（含两端）。

[byteOffset] 不能为负数，并且 `byteOffset + 4` 必须小于或等于此对象的长度。

### getInt64

```dart
int getInt64(int byteOffset, [Endian endian = Endian.big])
```

此对象中从指定 [byteOffset] 开始的 8 个字节以二进制补码形式所表示的（可能为负的）整数。

返回值的范围为 -2<sup>63</sup> 至 2<sup>63</sup> - 1（含两端）。

[byteOffset] 不能为负数，并且 `byteOffset + 8` 必须小于或等于此对象的长度。

### getInt8

```dart
int getInt8(int byteOffset)
```

此对象中指定 [byteOffset] 处的字节以二进制补码形式所表示的（可能为负的）整数。

返回值的范围为 -128 至 127（含两端）。

[byteOffset] 不能为负数，且必须小于此对象的长度。

### getUint16

```dart
int getUint16(int byteOffset, [Endian endian = Endian.big])
```

此对象中从指定 [byteOffset] 开始的 2 个字节以无符号二进制形式所表示的正整数。

返回值的范围为 0 至 2<sup>16</sup> - 1（含两端）。

[byteOffset] 不能为负数，并且 `byteOffset + 2` 必须小于或等于此对象的长度。

### getUint32

```dart
int getUint32(int byteOffset, [Endian endian = Endian.big])
```

此对象中从指定 [byteOffset] 开始的 4 个字节以无符号二进制形式所表示的正整数。

返回值的范围为 0 至 2<sup>32</sup> - 1（含两端）。

[byteOffset] 不能为负数，并且 `byteOffset + 4` 必须小于或等于此对象的长度。

### getUint64

```dart
int getUint64(int byteOffset, [Endian endian = Endian.big])
```

此对象中从指定 [byteOffset] 开始的 8 个字节以无符号二进制形式所表示的正整数。

返回值的范围为 0 至 2<sup>64</sup> - 1（含两端）。

[byteOffset] 不能为负数，并且 `byteOffset + 8` 必须小于或等于此对象的长度。

### getUint8

```dart
int getUint8(int byteOffset)
```

此对象中指定 [byteOffset] 处的字节以无符号二进制形式所表示的正整数。

返回值的范围为 0 至 255（含两端）。

[byteOffset] 不能为负数，且必须小于此对象的长度。

### setFloat32

```dart
void setFloat32(
  int byteOffset,
  double value, [
  Endian endian = Endian.big,
])
```

将此对象中从指定 [byteOffset] 开始的 4 个字节设置为指定 [value] 的 IEEE 754 单精度二进制浮点数（binary32）表示形式。

**请注意，此方法可能会损失精度。** 输入的 [value] 是一个 64 位浮点值，在存储之前会按照 IEEE 754 舍入规则转换为 32 位浮点值。如果 [value] 无法精确表示为 binary32，则会转换为最接近的 binary32 值；如果有两个 binary32 值同样接近，则使用最低有效位为 0 的那个。需要注意的是，有限（但很大）的值可能会转换为无穷大，而很小的非零值可能会转换为 0。

[byteOffset] 不能为负数，并且 `byteOffset + 4` 必须小于或等于此对象的长度。

### setFloat64

```dart
void setFloat64(
  int byteOffset,
  double value, [
  Endian endian = Endian.big,
])
```

将此对象中从指定 [byteOffset] 开始的 8 个字节设置为指定 [value] 的 IEEE 754 双精度二进制浮点数（binary64）表示形式。

[byteOffset] 不能为负数，并且 `byteOffset + 8` 必须小于或等于此对象的长度。

### setInt16

```dart
void setInt16(
  int byteOffset,
  int value, [
  Endian endian = Endian.big,
])
```

将此对象中从指定 [byteOffset] 开始的 2 个字节设置为指定 [value] 的二进制补码表示形式，[value] 必须能放入 2 个字节。

换句话说，[value] 的取值范围必须为 -2<sup>15</sup> 至 2<sup>15</sup> - 1（含两端）。

[byteOffset] 不能为负数，并且 `byteOffset + 2` 必须小于或等于此对象的长度。

### setInt32

```dart
void setInt32(
  int byteOffset,
  int value, [
  Endian endian = Endian.big,
])
```

将此对象中从指定 [byteOffset] 开始的 4 个字节设置为指定 [value] 的二进制补码表示形式，[value] 必须能放入 4 个字节。

换句话说，[value] 的取值范围必须为 -2<sup>31</sup> 至 2<sup>31</sup> - 1（含两端）。

[byteOffset] 不能为负数，并且 `byteOffset + 4` 必须小于或等于此对象的长度。

### setInt64

```dart
void setInt64(
  int byteOffset,
  int value, [
  Endian endian = Endian.big,
])
```

将此对象中从指定 [byteOffset] 开始的 8 个字节设置为指定 [value] 的二进制补码表示形式，[value] 必须能放入 8 个字节。

换句话说，[value] 的取值范围必须为 -2<sup>63</sup> 至 2<sup>63</sup> - 1（含两端）。

[byteOffset] 不能为负数，并且 `byteOffset + 8` 必须小于或等于此对象的长度。

### setInt8

```dart
void setInt8(int byteOffset, int value)
```

将此对象中指定 [byteOffset] 处的字节设置为指定 [value] 的二进制补码表示形式，[value] 必须能放入单个字节。

换句话说，[value] 必须在 -128 至 127 之间（含两端）。

[byteOffset] 不能为负数，且必须小于此对象的长度。

### setUint16

```dart
void setUint16(
  int byteOffset,
  int value, [
  Endian endian = Endian.big,
])
```

将此对象中从指定 [byteOffset] 开始的 2 个字节设置为指定 [value] 的无符号二进制表示形式，[value] 必须能放入 2 个字节。

换句话说，[value] 必须在 0 至 2<sup>16</sup> - 1 之间（含两端）。

[byteOffset] 不能为负数，并且 `byteOffset + 2` 必须小于或等于此对象的长度。

### setUint32

```dart
void setUint32(
  int byteOffset,
  int value, [
  Endian endian = Endian.big,
])
```

将此对象中从指定 [byteOffset] 开始的 4 个字节设置为指定 [value] 的无符号二进制表示形式，[value] 必须能放入 4 个字节。

换句话说，[value] 必须在 0 至 2<sup>32</sup> - 1 之间（含两端）。

[byteOffset] 不能为负数，并且 `byteOffset + 4` 必须小于或等于此对象的长度。

### setUint64

```dart
void setUint64(
  int byteOffset,
  int value, [
  Endian endian = Endian.big,
])
```

将此对象中从指定 [byteOffset] 开始的 8 个字节设置为指定 [value] 的无符号二进制表示形式，[value] 必须能放入 8 个字节。

换句话说，[value] 必须在 0 至 2<sup>64</sup> - 1 之间（含两端）。

[byteOffset] 不能为负数，并且 `byteOffset + 8` 必须小于或等于此对象的长度。

### setUint8

```dart
void setUint8(int byteOffset, int value)
```

将此对象中指定 [byteOffset] 处的字节设置为指定 [value] 的无符号二进制表示形式，[value] 必须能放入单个字节。

换句话说，[value] 必须在 0 至 255 之间（含两端）。

[byteOffset] 不能为负数，且必须小于此对象的长度。
</content>
