---
title: FormatException
slug: FormatException-class
---

Exception thrown when a string or some other data does not have an expected format and cannot be parsed or processed.

## 构造函数

### new

```dart
const FormatException([String message = "", dynamic source, int? offset])
```

Creates a new `FormatException` with an optional error [message].

Optionally also supply the actual [source] with the incorrect format, and the [offset] in the format where a problem was detected.

## 实例属性

### message
A message describing the format error.

### offset
The offset in [source] where the error was detected.

A zero-based offset into the source that marks the format error causing this exception to be created. If `source` is a string, this should be a string index in the range `0 <= offset <= source.length`.

If input is a string, the [toString] method may represent this offset as a line and character position. The offset should be inside the string, or at the end of the string.

May be omitted. If present, [source] should also be present if possible.

### source
The actual source input which caused the error.

This is usually a [String], but can be other types too. If it is a string, parts of it may be included in the [toString] message.

The source is `null` if omitted or unknown.

## 实例方法

### toString

```dart
String toString()
```

Returns a description of the format exception.

The description always contains the [message].

If [source] is present and is a string, the description will contain (at least a part of) the source. If [offset] is also provided, the part of the source included will contain that offset, and the offset will be marked.

If the source is a string and it contains a line break before offset, only the line containing offset will be included, and its line number will also be part of the description. Line and character offsets are 1-based.

