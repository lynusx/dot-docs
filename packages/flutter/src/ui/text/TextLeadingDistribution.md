---
title: TextLeadingDistribution
slug: TextLeadingDistribution-enum
---

{@macro dart.ui.textLeadingDistribution}

## 枚举值

### proportional
Distributes the [leading](https://en.wikipedia.org/wiki/Leading) of the text proportionally above and below the text, to the font's ascent/descent ratio.

{@template dart.ui.leading}
The leading of a text run is defined as `TextStyle.height * TextStyle.fontSize - TextStyle.fontSize`. When [TextStyle.height] is not set, the text run uses the leading specified by the font instead.
{@endtemplate}

### even
Distributes the ["leading"](https://en.wikipedia.org/wiki/Leading) of the text evenly above and below the text (i.e. evenly above the font's ascender and below the descender).

{@macro dart.ui.leading}

The leading can become negative when [TextStyle.height] is smaller than 1.0.

This is the default strategy used by CSS, known as ["half-leading"](https://www.w3.org/TR/css-inline-3/#half-leading).

