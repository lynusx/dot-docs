---
title: PlaceholderDimensions
slug: PlaceholderDimensions-class
---

保存表示文本中占位符尺寸所需的 [Size] 和基线。

占位符用于在文本布局中指定一块空白区域，供后续渲染由 [WidgetSpan] 定义的任意内联组件时使用。

另请参阅：

- [WidgetSpan]，[InlineSpan] 和 [PlaceholderSpan] 的子类，表示嵌入在文本中的内联组件。此组件占用的空间由一个占位符表示。
- [RichText]，一个支持文本内联组件的文本组件。

## 构造函数

### new

```dart
const PlaceholderDimensions({
  required Size size,
  required ui.PlaceholderAlignment alignment,
  TextBaseline? baseline,
  double? baselineOffset,
})
```

使用指定参数构造一个 [PlaceholderDimensions]。

`size` 和 `alignment` 为必需参数，因为占位符的尺寸至少需要 `size` 和 `alignment` 才能被完整定义。

## 静态属性

### empty

表示一个空占位符的常量。

## 实例属性

### alignment

占位符相对于文本的对齐方式。

另请参阅：

- [baseline]，当使用 [dart:ui.PlaceholderAlignment.baseline]、[dart:ui.PlaceholderAlignment.aboveBaseline] 或 [dart:ui.PlaceholderAlignment.belowBaseline] 时所对齐的基线。
- [baselineOffset]，字母基线与占位符上边缘之间的距离。

### baseline

要对齐的 [TextBaseline]。用于以下情形：

- [ui.PlaceholderAlignment.baseline]
- [ui.PlaceholderAlignment.aboveBaseline]
- [ui.PlaceholderAlignment.belowBaseline]
- [ui.PlaceholderAlignment.middle]

### baselineOffset

[baseline] 与占位符上边缘之间的距离。

仅当 [alignment] 为 [ui.PlaceholderAlignment.baseline] 时使用。

### size

占位符的宽度和高度尺寸。
