---
title: PlaceholderAlignment
slug: PlaceholderAlignment-enum
---

占位符相对于周围文本在垂直方向上的对齐方式。

由 [ParagraphBuilder.addPlaceholder] 使用。

## 枚举值

### baseline

将占位符的基线与该基线对齐。

使用此对齐模式时，必须指定一个非空的 [TextBaseline]。

### aboveBaseline

将占位符的下边缘与基线对齐，使占位符位于基线之上。

使用此对齐模式时，必须指定一个非空的 [TextBaseline]。

### belowBaseline

将占位符的上边缘与指定的基线对齐，使占位符悬挂在基线之下。

使用此对齐模式时，必须指定一个非空的 [TextBaseline]。

### top

将占位符的上边缘与文本的上边缘对齐。

当占位符非常高时，多出的空间会从顶部悬挂下来，延伸穿过该行的底部。

### bottom

将占位符的下边缘与文本的下边缘对齐。

当占位符非常高时，多出的空间会从底部升起，延伸穿过该行的顶部。

### middle

将占位符的中点与文本的中点对齐。

当占位符非常高时，多出的空间会从该行的顶部和底部均等地增长。
