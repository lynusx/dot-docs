---
title: SemanticsLabelBuilder
slug: SemanticsLabelBuilder-class
---

用于创建语义正确的拼接标签的构建器，能正确处理文本方向和间距。

此构建器有助于解决拼接多个文本片段时的复杂性，同时处理特定语言的细微差异，例如从右到左（RTL）与从左到右（LTR）的文本方向，以及正确的间距。

用法示例：

```dart
SemanticsLabelBuilder builder = SemanticsLabelBuilder()
  ..addPart('Hello')
  ..addPart('world');
String label = builder.build(); // "Hello world"
```

对于需要正确支持 RTL 的多语言文本：

```dart
SemanticsLabelBuilder builder = SemanticsLabelBuilder(textDirection: TextDirection.ltr)
  ..addPart('Welcome', textDirection: TextDirection.ltr)
  ..addPart('مرحبا', textDirection: TextDirection.rtl); // Arabic
String label = builder.build(); // "Welcome \u202Bمرحبا\u202C" (with Unicode embedding)
```

## 构造函数

### new

```dart
SemanticsLabelBuilder({String separator = ' ', TextDirection? textDirection})
```

创建一个新的 [SemanticsLabelBuilder]。

[separator] 用于文本片段之间（默认为空格）。[textDirection] 指定拼接后标签的整体文本方向。

## 实例属性

### isEmpty

no setter
如果尚未向此构建器添加任何片段，则返回 true。

### length

no setter
返回已添加到此构建器的片段数量。

### separator

文本片段之间使用的分隔符。

### textDirection

拼接后标签的整体文本方向。

## 实例方法

### addPart

```dart
void addPart(String label, {TextDirection? textDirection})
```

添加一个文本片段。

如果指定了 [textDirection]，则会将其用于此特定片段。空片段会被忽略。

### build

```dart
String build()
```

根据已添加的片段构建并返回拼接后的标签。

此方法会正确处理文本方向和间距，拼接所有片段。

### clear

```dart
void clear()
```

清除此构建器中的所有片段，使其可以被重复使用。
