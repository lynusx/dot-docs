---
title: BoxWidthStyle
slug: BoxWidthStyle-enum
---

定义 [Paragraph.getBoxesForRange] 返回的方框在水平方向上的多种限定方式。

控制高度的类似属性参阅 [BoxHeightStyle]。

## 枚举值

### tight

提供紧凑的边界框，各行方框的宽度分别贴合各自的文本片段。

### max

按需在每行的开头和/或结尾添加最多两个额外方框，使该行方框的宽度与段落中最宽一行的宽度相同。

只有当该行相应边缘处对应的方框未覆盖到段落最大宽度时，才会添加这些额外方框。
