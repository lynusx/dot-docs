---
title: MultiPreviewThemeData
slug: MultiPreviewThemeData-class
---

A [PreviewThemeData] that applies multiple themes in sequence, where the first theme in the list is the outermost wrapper.

## 构造函数

### new

```dart
const MultiPreviewThemeData(List<PreviewThemeData> themes)
```

Creates a [MultiPreviewThemeData] that applies [themes] in sequence, nesting them from first (outermost) to last (innermost).

## 实例属性

### themes
The list of themes to apply.

