---
title: LicenseParagraph
slug: LicenseParagraph-class
---

A string that represents one paragraph in a [LicenseEntry].

See [LicenseEntry.paragraphs].

## 构造函数

### new

```dart
const LicenseParagraph(String text, int indent)
```

Creates a string for a license entry paragraph.

## 静态属性

### centeredIndent
A constant that represents "centered" alignment for [indent].

## 实例属性

### indent
How many steps of indentation the paragraph has.

- 0 means the paragraph is not indented.
- 1 means the paragraph is indented one unit of indentation.
- 2 means the paragraph is indented two units of indentation.

...and so forth.

In addition, the special value [centeredIndent] can be used to indicate that rather than being indented, the paragraph is centered.

### text
The text of the paragraph.

Should not have any leading or trailing whitespace.

