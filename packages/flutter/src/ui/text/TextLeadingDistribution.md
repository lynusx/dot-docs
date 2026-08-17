---
title: TextLeadingDistribution
slug: TextLeadingDistribution-enum
---

{@macro dart.ui.textLeadingDistribution}

## 枚举值

### proportional

按字体上升高度/下降高度的比例，将文本的[行距](https://en.wikipedia.org/wiki/Leading)按比例分布在文本上方和下方。

{@template dart.ui.leading}
一个文本片段的行距定义为 `TextStyle.height * TextStyle.fontSize - TextStyle.fontSize`。当未设置 [TextStyle.height] 时，该文本片段改用字体指定的行距。
{@endtemplate}

### even

将文本的["行距"](https://en.wikipedia.org/wiki/Leading)平均分布在文本上方和下方（即在字体的上升部分之上和下降部分之下平均分布）。

{@macro dart.ui.leading}

当 [TextStyle.height] 小于 1.0 时，行距可能变为负值。

这是 CSS 使用的默认策略，称为["半行距"（half-leading）](https://www.w3.org/TR/css-inline-3/#half-leading)。
