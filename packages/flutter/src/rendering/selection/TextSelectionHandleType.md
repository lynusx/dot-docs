---
title: TextSelectionHandleType
slug: TextSelectionHandleType-enum
---

要显示的选择控点类型。

对于混合方向的文本，两个控点可能是同一类型。示例：

- LTR 文本：'the &lt;quick brown&gt; fox'：

'&lt;' 以 [left] 类型绘制，'&gt;' 以 [right] 类型绘制。

- RTL 文本：'XOF &lt;NWORB KCIUQ&gt; EHT'：

与上面相同。

- 混合文本：'&lt;the NWOR&lt;B KCIUQ fox'

此处选中的是 'the QUICK B'，但 'QUICK BROWN' 是 RTL 文本。两者都以 [left] 类型绘制。

另请参阅：

- [TextDirection]，其中更详细地讨论了从左到右和从右到左的文本。

## 枚举值

### left

选择控点位于选区端点的左侧。

### right

选择控点位于选区端点的右侧。

### collapsed

选区的起始和结束位置在此点重合。
