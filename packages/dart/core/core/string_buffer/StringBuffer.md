---
title: StringBuffer
slug: StringBuffer-class
---

用于高效拼接字符串的类。

允许使用 `write*()` 系列方法增量构建字符串，只有调用 [toString] 时才会将这些字符串拼接为单个字符串。

示例：

```dart
final buffer = StringBuffer('DART');
print(buffer.length); // 4
```

使用 [write] 可以将对象的字符串表示（由 [Object.toString] 返回）添加到缓冲区，该方法也可用于直接添加字符串。

```
buffer.write(' is open source');
print(buffer.length); // 19
print(buffer); // DART is open source

const int dartYear = 2011;
buffer
  ..write(' since ') // 写入一个字符串。
  ..write(dartYear); // 写入一个 int。
print(buffer); // DART is open source since 2011
print(buffer.length); // 30
```

使用 [writeln] 可以在对象的字符串表示之后添加换行符。不带参数调用 [writeln] 会向缓冲区添加一个换行符。

```
buffer.writeln(); // 内容为 "DART is open source since 2011\n"。
buffer.writeln('-' * (buffer.length - 1)); // 30 个 '-' 和一个换行符。
print(buffer.length); // 62
```

使用 [writeAll] 可以向缓冲区写入多个对象。

```
const separator = '-';
buffer.writeAll(['Dart', 'is', 'fun!'], separator);
print(buffer.length); // 74
print(buffer);
// DART is open source since 2011
// ------------------------------
// Dart-is-fun!
```

使用 [writeCharCode] 可以将 Unicode 码点 `charCode` 的字符串表示添加到缓冲区。

```
buffer.writeCharCode(0x0A); // LF（换行符）
buffer.writeCharCode(0x44); // 'D'
buffer.writeCharCode(0x61); // 'a'
buffer.writeCharCode(0x72); // 'r'
buffer.writeCharCode(0x74); // 't'
print(buffer.length); // 79
```

使用 [toString] 可以将内容转换为单个字符串。

```
final text = buffer.toString();
print(text);
// DART is open source since 2011
// ------------------------------
// Dart-is-fun!
// Dart
```

使用 [clear] 可以清空缓冲区以便重复使用。

```
buffer.clear();
print(buffer.isEmpty); // true
print(buffer.length); // 0
```

## 构造函数

### new

```dart
StringBuffer([Object content = ""])
```

创建一个包含指定 [content] 的字符串缓冲区。

## 实例属性

### isEmpty

no setter
返回缓冲区是否为空，这是一个常数时间操作。

### isNotEmpty

no setter
返回缓冲区是否非空，这是一个常数时间操作。

### length

no setter
返回目前已累积内容的长度，这是一个常数时间操作。

## 实例方法

### clear

```dart
void clear()
```

清空该字符串缓冲区。

### toString

```dart
String toString()
```

以单个字符串的形式返回缓冲区内容。

### writeln

```dart
void writeln([Object? obj = ""])
```

写入 [object] 的字符串表示，随后写入一个换行符。

等价于先调用 `buffer.write(object)`，再调用 `buffer.write("\n")`。

换行符始终表示为 `"\n"`，不会使用平台特定的行结束符，例如 Windows 上的 `"\r\n"`。

请注意，调用 `buffer.writeln(null)` 会在换行符之前写入字符串 `"null"`。推荐的做法是省略参数，或显式传入空字符串，以便只写入换行符。
