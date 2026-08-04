---
title: TextWidthBasis
slug: TextWidthBasis-enum
---

The different ways of measuring the width of one or more lines of text.

See [Text.textWidthBasis], for example.

## 枚举值

### parent
multiline text will take up the full width given by the parent. For single line text, only the minimum amount of width needed to contain the text will be used. A common use case for this is a standard series of paragraphs.

### longestLine
The width will be exactly enough to contain the longest line and no longer. A common use case for this is chat bubbles.

