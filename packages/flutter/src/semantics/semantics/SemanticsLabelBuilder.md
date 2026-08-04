---
title: SemanticsLabelBuilder
slug: SemanticsLabelBuilder-class
---

Builder for creating semantically correct concatenated labels with proper text direction handling and spacing.

This builder helps address the complexity of concatenating multiple text parts while handling language-specific nuances like RTL vs LTR text direction and proper spacing.

Example usage:
```dart
SemanticsLabelBuilder builder = SemanticsLabelBuilder()
  ..addPart('Hello')
  ..addPart('world');
String label = builder.build(); // "Hello world"
```

For multilingual text with proper RTL support:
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

Creates a new [SemanticsLabelBuilder].

The [separator] is used between text parts (defaults to space). The [textDirection] specifies the overall text direction for the concatenated label.

## 实例属性

### isEmpty
no setter
Returns true if no parts have been added to this builder.

### length
no setter
Returns the number of parts added to this builder.

### separator
The separator used between text parts.

### textDirection
The overall text direction for the concatenated label.

## 实例方法

### addPart

```dart
void addPart(String label, {TextDirection? textDirection})
```

Adds a text part.

If [textDirection] is specified, it will be used for this specific part. Empty parts are ignored.

### build

```dart
String build()
```

Builds and returns the concatenated label from the added parts.

This method concatenates all parts with proper text direction handling and spacing.

### clear

```dart
void clear()
```

Clears all parts from this builder, allowing it to be reused.

