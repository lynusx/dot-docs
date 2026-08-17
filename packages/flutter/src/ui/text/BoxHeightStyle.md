---
title: BoxHeightStyle
slug: BoxHeightStyle-enum
---

定义 [Paragraph.getBoxesForRange] 返回的方框在垂直方向上的多种限定方式。

控制宽度的类似属性参阅 [BoxWidthStyle]。

## 枚举值

### tight

提供紧凑的边界框，各方框的高度分别贴合各自的文本片段。此样式可能导致边界框高度不一，无法与相邻方框很好地衔接。

### max

方框的高度取该行所有文本片段中的最大高度，同一行内的所有方框高度相同。

存在额外行间距时，这不保证方框会覆盖该行的整个垂直高度。

要覆盖整行，参阅 [BoxHeightStyle.includeLineSpacingTop]、[BoxHeightStyle.includeLineSpacingMiddle] 和 [BoxHeightStyle.includeLineSpacingBottom] 这几种样式。

### includeLineSpacingMiddle

扩展边界的上下边缘，以完全覆盖任何行间距。

每个方框的上下边缘会分别覆盖该行上方一半、下方一半的间距空间。

{@template dart.ui.boxHeightStyle.includeLineSpacing}
每行的上边缘应与上一行的下边缘重合，无论存在多少行间距，垂直方向的覆盖都不应出现空隙。由于第一行之上和最后一行之下不存在额外空间，因此不会为它们添加行间距。
{@endtemplate}

### includeLineSpacingTop

扩展边界的上边缘，以完全覆盖任何行间距。

行间距会被添加到方框的顶部。

{@macro dart.ui.boxHeightStyle.includeLineSpacing}

### includeLineSpacingBottom

扩展边界的下边缘，以完全覆盖任何行间距。

行间距会被添加到方框的底部。

{@macro dart.ui.boxHeightStyle.includeLineSpacing}

### strut

根据此段落 [StrutStyle] 的度量信息计算方框高度。

基于 strut 的方框在整个段落中会保持一致的高度，每行的上边缘会与上一行的下边缘对齐。字形有可能延伸到这些方框之外。
