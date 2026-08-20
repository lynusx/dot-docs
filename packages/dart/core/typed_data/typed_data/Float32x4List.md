---
title: Float32x4List
slug: Float32x4List-class
---

[Float32x4] 数值的定长列表，可作为 [TypedData] 查看。

对于长列表，此实现的空间和时间效率通常比默认的 [List] 实现高得多。

如果某个类尝试继承或实现 `Float32x4List`，则会产生编译时错误。

## 构造函数

### new

```dart
Float32x4List(int length)
```

创建一个指定长度（以元素为单位）的 [Float32x4List]，其所有元素初始值均为 0。

该列表基于一个恰好包含 [length] 乘以 16 个字节的 [ByteBuffer]。

### fromList

```dart
Float32x4List.fromList(List<Float32x4> elements)
```

创建一个与 [elements] 列表长度相同的 [Float32x4List]，并复制其中的元素。

该列表基于一个恰好包含 `elements.length` 乘以 16 个字节的 [ByteBuffer]。

### sublistView

```dart
Float32x4List.sublistView(TypedData data, [int start = 0, int? end])
```

为 [data] 的某个元素范围创建一个 [Float32x4List] 视图。

为 `data.buffer` 中对应 [data] 从 [start] 到 [end] 之间元素的范围创建一个视图。如果 [data] 是类型化数据列表（如 [Uint16List]），则该视图作用于索引从 [start] 到 [end] 的这些元素所占的字节；如果 [data] 是 [ByteData]，则将其视为字节列表处理。

如果提供了 [start] 和 [end]，则二者必须满足

0 &le; `start` &le; `end` &le; _elementCount_

其中 _elementCount_ 是 [data] 中的元素个数，对于类型化数据列表，该值与 [List.length] 相同。

如果省略，[start] 默认值为 0，[end] 默认值为 _elementCount_。

所查看字节范围的起始和结束索引必须是 16 的倍数。

### view

```dart
Float32x4List.view(ByteBuffer buffer, [int offsetInBytes = 0, int? length])
```

创建 [buffer] 中指定区域的 [Float32x4List] _视图_。

对 [Float32x4List] 所做的更改会反映到字节缓冲区中，反之亦然。如果未指定该区域的 [offsetInBytes] 索引，则默认值为 0（即字节缓冲区中的第一个字节）；如果未提供长度，则该视图将延伸到字节缓冲区的末尾。

[offsetInBytes] 和 [length] 都不能为负数，并且 [offsetInBytes] + ([length] * [bytesPerElement]) 必须小于或等于 [buffer] 的长度。

[offsetInBytes] 必须是 [bytesPerElement] 的倍数。

请注意，从 [TypedData] 列表或字节数据创建视图时，该列表或字节数据本身可能就是某个更大缓冲区上的一个视图，且其 [TypedData.offsetInBytes] 大于 0。仅仅执行 `Float32x4List.view(other.buffer, 0, count)` 可能无法指向你想要的字节。此时你可能需要改为：

```dart
Float32x4List.view(other.buffer, other.offsetInBytes, count)
```

或者，也可以使用 [Float32x4List.sublistView]，它已经包含了这一计算：

```dart
Float32x4List.sublistView(other, 0, count);
```

（第三个参数是结束索引而不是长度，所以如果起始位置大于 0，也不需要相应地减少 count）。

## 实例方法

### asUnmodifiableView

```dart
Float32x4List asUnmodifiableView()
```

此 [Float32x4List] 的只读视图。

### sublist

```dart
Float32x4List sublist(int start, [int? end])
```

创建一个新列表，包含 [start] 和 [end] 之间的元素。

新列表是一个 `Float32x4List`，包含此列表中位置大于或等于 [start] 且小于 [end] 的元素，顺序与其在此列表中出现的顺序相同。

```dart
var numbers = Float32x4List.fromList([
  Float32x4(0, 1, 2, 3),
  Float32x4(1, 2, 3, 4),
  Float32x4(2, 3, 4, 5),
  Float32x4(3, 4, 5, 6),
  Float32x4(4, 5, 6, 7),
]);
print(numbers.sublist(1, 2)); // [Float32x4(1, 2, 3, 4)]
print(numbers.sublist(1, 2).runtimeType); // Float32x4List
```

如果省略 [end]，则默认值为此列表的 [length]。

```dart
print(numbers.sublist(4)); // [Float32x4(4, 5, 6, 7)]
```

`start` 和 `end` 的位置必须满足关系式 0 ≤ `start` ≤ `end` ≤ `this.length`。如果 `end` 等于 `start`，则返回的列表为空。

## 操作符

### +

```dart
List<Float32x4> operator +(List<Float32x4> other)
```

此列表与 [other] 拼接后的结果。

如果 [other] 也是 [Float32x4List]，则结果是一个新的 [Float32x4List]；否则结果是一个普通的可增长 `List<Float32x4>`。
</content>
