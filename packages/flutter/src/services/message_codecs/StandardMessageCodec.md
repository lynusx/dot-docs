---
title: StandardMessageCodec
slug: StandardMessageCodec-class
---

使用 Flutter 标准二进制编码的 [MessageCodec]。

支持的消息是以下形式的无环值：

- null
- [bool]
- [num]
- [String]
- [Uint8List]、[Int32List]、[Int64List]、[Float64List]
- 由受支持值组成的 [List]
- 从受支持值映射到受支持值的 [Map]

无论内容如何，解码后的值都会使用 `List<Object?>` 和 `Map<Object?, Object?>`。

[decodeMessage] 返回的类型是 `dynamic`（而非 `Object?`），这意味着*不会对其返回值执行任何类型检查*。强烈建议立即将返回值转换为已知类型，以防止因拼写错误而导致运行时错误——而这类错误原本是类型检查器可以捕获的。

该编解码器可以通过子类重写 [writeValue] 和 [readValueOfType] 来扩展。

## Android 特定说明

在 Android 上，消息的表示方式如下：

- null：null
- [bool]\：`java.lang.Boolean`
- [int]\：可用 32 位补码表示的值用 `java.lang.Integer`；否则用 `java.lang.Long`
- [double]\：`java.lang.Double`
- [String]\：`java.lang.String`
- [Uint8List]\：`byte[]`
- [Int32List]\：`int[]`
- [Int64List]\：`long[]`
- [Float64List]\：`double[]`
- [List]\：`java.util.ArrayList`
- [Map]\：`java.util.HashMap`

从 Java 端发送 `java.math.BigInteger` 时，会将其转换为一个 [String]，内容为该整数的十六进制表示。（该值会被标记为大整数；此类的子类可以做成原生支持它；相关讨论参见 [writeValue]。）此编解码器不支持从 Dart 端发送大整数。

## iOS 特定说明

在 iOS 上，消息的表示方式如下：

- null：nil
- [bool]\：`NSNumber numberWithBool:`
- [int]\：可用 32 位补码表示的值用 `NSNumber numberWithInt:`；否则用 `NSNumber numberWithLong:`
- [double]\：`NSNumber numberWithDouble:`
- [String]\：`NSString`
- [Uint8List]、[Int32List]、[Int64List]、[Float64List]\：`FlutterStandardTypedData`
- [List]\：`NSArray`
- [Map]\：`NSDictionary`

## 构造函数

### new

```dart
const StandardMessageCodec()
```

创建一个使用 Flutter 标准二进制编码的 [MessageCodec]。

## 实例方法

### readSize

```dart
int readSize(ReadBuffer buffer)
```

从 [buffer] 中读取一个由 [writeSize] 写入的非负整数。

此方法供重写 [readValueOfType] 的子类使用。

### readValue

```dart
Object? readValue(ReadBuffer buffer)
```

从 [buffer] 中读取一个由 [writeValue] 写入的值。

此方法供重写 [readValueOfType] 的子类使用。

### readValueOfType

```dart
Object? readValueOfType(int type, ReadBuffer buffer)
```

从 [buffer] 中读取指定 [type] 的值。

可以通过重写此方法来扩展该编解码器，对扩展未处理的类型调用 super。相关讨论参见 [writeValue]。

### writeSize

```dart
void writeSize(WriteBuffer buffer, int value)
```

将非负的 32 位整数 [value] 写入 [buffer]，使用一种针对小数值优化的可变长（1~5 字节）编码。

此方法供重写 [writeValue] 的子类使用。

### writeValue

```dart
void writeValue(WriteBuffer buffer, Object? value)
```

将 [value] 写入 [buffer]：先写入一个类型判别字节，再写入值本身。

此方法可能被递归调用，以序列化容器类型的值。

类型判别符 0 到 127（含）保留供基类使用，具体如下：

- null = 0
- true = 1
- false = 2
- 32 位整数 = 3
- 64 位整数 = 4
- 更大的整数 = 5（见下文）
- 64 位浮点数 = 6
- String = 7
- Uint8List = 8
- Int32List = 9
- Int64List = 10
- Float64List = 11
- List = 12
- Map = 13
- Float32List = 14
- 保留供未来扩展使用：15..127

可以通过重写此方法来扩展该编解码器，对扩展未处理的值调用 super。扩展所使用的类型判别符必须大于或等于 128，以避免与该基类未来的其他扩展冲突。

"更大的整数"类型（值为 5）从不会被 [writeValue] 使用。子类可以用该类型来表示来自其他包的大整数。其格式是先写入类型字节（0x05），再写入实际数字——以 ASCII 字符串形式给出该整数的十六进制表示，该字符串的长度按 [writeSize] 编码，随后是字符串字节本身。在 Android 上，这会被转换为一个 `java.math.BigInteger` 对象。在 iOS 上，返回的是该字符串表示形式。

