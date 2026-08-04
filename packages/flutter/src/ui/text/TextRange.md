---
title: TextRange
slug: TextRange-class
---

A range of characters in a string of text.

## 构造函数

### new

```dart
const TextRange({required int start, required int end})
```

Creates a text range.

The [start] and [end] arguments must not be null. Both the [start] and [end] must either be greater than or equal to zero or both exactly -1.

The text included in the range includes the character at [start], but not the one at [end].

Instead of creating an empty text range, consider using the [empty] constant.

### collapsed

```dart
const TextRange.collapsed(int offset)
```

A text range that starts and ends at offset.

The [offset] argument must be non-null and greater than or equal to -1.

## 静态属性

### empty
A text range that contains nothing and is not in the text.

## 实例属性

### end
The next index after the characters in this range.

If [start] and [end] are both -1, the text range is empty.

### isCollapsed
no setter
Whether this range is empty (but still potentially placed inside the text).

### isNormalized
no setter
Whether the start of this range precedes the end.

### isValid
no setter
Whether this range represents a valid position in the text.

### start
The index of the first character in the range.

If [start] and [end] are both -1, the text range is empty.

## 实例方法

### textAfter

```dart
String textAfter(String text)
```

The text after this range.

### textBefore

```dart
String textBefore(String text)
```

The text before this range.

### textInside

```dart
String textInside(String text)
```

The text inside this range.

