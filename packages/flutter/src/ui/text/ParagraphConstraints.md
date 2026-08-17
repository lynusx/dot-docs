---
title: ParagraphConstraints
slug: ParagraphConstraints-class
---

[Paragraph] 对象的布局约束。

此类的实例通常与 [Paragraph.layout] 搭配使用。

唯一可以指定的约束是 [width]，详情参阅 [width] 处的说明。

## 构造函数

### new

```dart
const ParagraphConstraints({required double width})
```

创建用于布局段落的约束。

[width] 参数不能为空。

## 实例属性

### width

段落在计算字形位置时应使用的宽度。

如果可能，段落会在达到此宽度之前选择一处软换行；如果没有可用的软换行，段落会在达到此宽度之前选择一处硬换行。如果这会导致在还未放置任何字符的情况下就强制换行（即待布局的下一个字符无法容纳在给定的宽度约束内），则允许该字符溢出宽度约束，并在其后强制换行（即使紧接着还有一个显式换行符）。

宽度会影响省略号的应用方式，详情参阅 [ParagraphStyle.new] 处的说明。

在使用 [ParagraphBuilder] 构建 [Paragraph] 时，此宽度也用于根据 [ParagraphStyle] 中描述的 [TextAlign] 对齐方式来定位字形。
