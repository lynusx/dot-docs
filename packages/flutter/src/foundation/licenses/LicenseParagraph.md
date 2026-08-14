---
title: LicenseParagraph
slug: LicenseParagraph-class
---

表示 [LicenseEntry] 中一个段落的字符串。

参阅 [LicenseEntry.paragraphs]。

## 构造函数

### new

```dart
const LicenseParagraph(String text, int indent)
```

为许可证条目段落创建一个字符串。

## 静态属性

### centeredIndent

表示 [indent] "居中" 对齐方式的常量。

## 实例属性

### indent

该段落的缩进级数。

- 0 表示该段落没有缩进。
- 1 表示该段落缩进了一个缩进单位。
- 2 表示该段落缩进了两个缩进单位。

……以此类推。

此外，特殊值 [centeredIndent] 可用于表示该段落是居中显示，而非缩进。

### text

该段落的文本。

不应包含任何前导或尾随空白字符。
