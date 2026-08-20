---
title: IOSink
slug: IOSink-class
---

字节输出与文本输出的结合体。

[IOSink] 将字节流的 [StreamSink] 与 [StringSink] 结合在一起，可以方便地同时输出字节和文本。

`IOSink` 的设计目的是写入字节。通过 [write] 或 [writeCharCode] 写入的字符串会使用 [encoding] 转换为字节。通过 [add] 或 [addStream] 添加的整数数据会被当作字节数据处理，并会像 [int.toUnsigned] 那样截断为无符号 8 位值。这类转换发生的具体时机不作保证，取决于该 sink 背后的具体实现。

写入文本（[write]）和添加字节（[add]）可以自由交替进行。

在通过 [addStream] 添加流的过程中，任何进一步向 [IOSink] 添加或写入数据的尝试都会失败，直到该 [addStream] 完成为止。

在 sink 关闭后再向 [IOSink] 添加数据会导致错误。

## 构造函数

### new

```dart
IOSink(StreamConsumer<List<int>> target, {Encoding encoding = utf8})
```

创建一个输出到字节 [StreamConsumer] 类型的 [target] 的 [IOSink]。

通过 [StreamSink] 相关方法写入的文本，会先使用 [encoding] 编码为字节，再输出到 [target]。

## 实例属性

### done

无设置方法
一个 Future，当消费者关闭或发生错误时完成。

此 Future 与 [close] 返回的 Future 相同。

### encoding

写入字符串时使用的 [Encoding]。

根据底层消费者的不同，此属性可能是可变的。

## 实例方法

### add

```dart
void add(List<int> data)
```

将字节 [data] 添加到目标消费者，忽略 [encoding]。

此方法不受 [encoding] 影响，[data] 列表会作为一次流事件直接传递给目标消费者。

在通过 [addStream] 添加流的过程中，不得调用此方法。

此操作是非阻塞的。要获取此调用产生的任何错误，请参阅 [flush] 或 [done]。

数据列表一旦传给 `add` 后就不应再被修改，因为目标消费者收到的是原始列表还是修改后的列表并没有明确定义。

[data] 中不在 0 到 255 范围内的值，在使用前会像 [int.toUnsigned] 那样被截断为其低 8 位。

### addError

```dart
void addError(error, [StackTrace? stackTrace])
```

将该错误作为一次错误事件传递给目标消费者。

在通过 [addStream] 添加流的过程中，不得调用此方法。

此操作是非阻塞的。要获取此调用产生的任何错误，请参阅 [flush] 或 [done]。

### addStream

```dart
Future addStream(Stream<List<int>> stream)
```

添加给定 [stream] 的所有元素。

返回一个 [Future]，当给定 [stream] 的所有元素都添加完毕后完成。

如果流中包含错误，`addStream` 会在该错误处终止，返回的 Future 也会以该错误完成。

在通过此方法添加流的过程中，不得再次调用此方法。

[stream] 发出的列表中不在 0 到 255 范围内的值，在使用前会像 [int.toUnsigned] 那样被截断为其低 8 位。

### close

```dart
Future close()
```

关闭目标消费者。

注意：写入 [IOSink] 的数据可能会被缓冲，调用 `close()` 不一定会刷新这些数据。要刷新所有缓冲的写入数据，请在调用 `close()` 之前先调用 `flush()`。

### flush

```dart
Future flush()
```

返回一个 [Future]，当所有缓冲数据都被底层 [StreamConsumer] 接受后完成。

在 [addStream] 尚未完成时，不得调用此方法。

注意：这不一定等同于数据已被操作系统刷新。

### write

```dart
void write(Object? object)
```

通过调用 [Object.toString] 将 [object] 转换为字符串，并将转换结果编码后 [add] 到目标消费者。

此操作是非阻塞的。要获取此调用产生的任何错误，请参阅 [flush] 或 [done]。

### writeAll

```dart
void writeAll(Iterable objects, [String separator = ""])
```

遍历给定的 [objects] 并依次 [write] 它们。

如果提供了 [separator]，则会在 objects 的任意两个元素之间写入一次 `separator`。

此操作是非阻塞的。要获取此调用产生的任何错误，请参阅 [flush] 或 [done]。

### writeCharCode

```dart
void writeCharCode(int charCode)
```

写入 [charCode] 对应的字符。

此方法等价于 `write(String.fromCharCode(charCode))`。

此操作是非阻塞的。要获取此调用产生的任何错误，请参阅 [flush] 或 [done]。

### writeln

```dart
void writeln([Object? object = ""])
```

通过调用 [Object.toString] 将 [object] 转换为字符串，将结果写入 `this`，并在末尾追加一个换行符。

此操作是非阻塞的。要获取此调用产生的任何错误，请参阅 [flush] 或 [done]。
