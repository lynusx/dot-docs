---
title: TextRange
slug: TextRange-class
---

文本字符串中的一段字符范围。

## 构造函数

### new

```dart
const TextRange({required int start, required int end})
```

创建一个文本范围。

[start] 和 [end] 参数不能为空，两者必须都大于或等于零，或者都恰好为 -1。

此范围所包含的文本包括 [start] 处的字符，但不包括 [end] 处的字符。

不要创建一个空文本范围，可考虑使用 [empty] 常量。

### collapsed

```dart
const TextRange.collapsed(int offset)
```

一个起点和终点都在 offset 处的文本范围。

[offset] 参数不能为空，且必须大于或等于 -1。

## 静态属性

### empty

一个不包含任何内容、且不在文本中的文本范围。

## 实例属性

### end

此范围内字符之后紧接的下一个索引。

如果 [start] 和 [end] 都为 -1，此文本范围为空。

### isCollapsed

无设置器（no setter）
此范围是否为空（但仍可能被放置在文本内部）。

### isNormalized

无设置器（no setter）
此范围的起点是否在终点之前。

### isValid

无设置器（no setter）
此范围是否代表文本中的一个合法位置。

### start

此范围内第一个字符的索引。

如果 [start] 和 [end] 都为 -1，此文本范围为空。

## 实例方法

### textAfter

```dart
String textAfter(String text)
```

此范围之后的文本。

### textBefore

```dart
String textBefore(String text)
```

此范围之前的文本。

### textInside

```dart
String textInside(String text)
```

此范围内部的文本。
