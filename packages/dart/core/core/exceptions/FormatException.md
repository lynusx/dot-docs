---
title: FormatException
slug: FormatException-class
---

当字符串或其他数据不符合预期格式，无法被解析或处理时抛出的异常。

## 构造函数

### new

```dart
const FormatException([String message = "", dynamic source, int? offset])
```

创建一个新的 `FormatException`，可选带有错误信息 [message]。

也可以选择提供格式有误的实际来源 [source]，以及检测到问题所在的偏移量 [offset]。

## 实例属性

### message

描述格式错误的信息。

### offset

在 [source] 中检测到错误的偏移量。

指向源数据中导致此异常创建的格式错误位置的从零开始的偏移量。如果 `source` 是字符串，该值应为字符串索引，取值范围为 `0 <= offset <= source.length`。

如果输入是字符串，[toString] 方法可能会将该偏移量表示为行号与字符位置。偏移量应位于字符串内部，或字符串末尾。

可以省略。如果提供了该值，[source] 也应尽可能一并提供。

### source

导致该错误的实际输入源。

通常是 [String]，但也可以是其他类型。如果它是字符串，部分内容可能会包含在 [toString] 的消息中。

如果省略或未知，source 为 `null`。

## 实例方法

### toString

```dart
String toString()
```

返回格式异常的描述信息。

该描述始终包含 [message]。

如果提供了 [source] 且它是字符串，描述中会包含源数据（至少一部分）。如果同时提供了 [offset]，则包含的部分会涵盖该偏移量，并会标出偏移位置。

如果源数据是字符串，且在偏移量之前包含换行符，则只会包含偏移量所在的那一行，其行号也会作为描述的一部分。行号和字符偏移量均从 1 开始计数。
