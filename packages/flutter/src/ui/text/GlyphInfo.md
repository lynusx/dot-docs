---
title: GlyphInfo
slug: GlyphInfo-class
---

段落内某个字符（或一串视觉上相连的字符）的度量信息。

另请参阅：

- [Paragraph.getGlyphInfoAt]，查找与文本中某个代码单元关联的 [GlyphInfo]。
- [Paragraph.getClosestGlyphInfoForOffset]，查找屏幕上最接近给定 [Offset] 的字形的 [GlyphInfo]。

## 构造函数

### new

```dart
GlyphInfo(
  Rect graphemeClusterLayoutBounds,
  TextRange graphemeClusterCodeUnitRange,
  TextDirection writingDirection,
)
```

使用给定的值创建一个 [GlyphInfo]。

## 实例属性

### graphemeClusterCodeUnitRange

文本中该关联字符的 UTF-16 范围。

### graphemeClusterLayoutBounds

该关联字符的布局边界矩形，以段落坐标系表示。

这**不是**紧密贴合字符轮廓的边界框。所报告的垂直范围来自字体度量（而非字形度量），水平范围是该字符的水平步进量。

### writingDirection

此 [GlyphInfo] 内的书写方向。
