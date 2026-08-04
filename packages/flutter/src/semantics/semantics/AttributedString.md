---
title: AttributedString
slug: AttributedString-class
---

A string that carries a list of [StringAttribute]s.

## 构造函数

### new

```dart
AttributedString(
  String string, {
  List<StringAttribute> attributes = const <StringAttribute>[],
})
```

Creates a attributed string.

The [TextRange] in the [attributes] must be inside the length of the [string].

The [attributes] must not be changed after the attributed string is created.

## 实例属性

### attributes
The attributes this string carries.

The list must not be modified after this string is created.

### string
The plain string stored in the attributed string.

## 操作符

### +

```dart
AttributedString operator +(AttributedString other)
```

Returns a new [AttributedString] by concatenate the operands

The string attribute list of the returned [AttributedString] will contains the string attributes from both operands with updated text ranges.

### ==

```dart
bool operator ==(Object other)
```

override
Two [AttributedString]s are equal if their string and attributes are.

