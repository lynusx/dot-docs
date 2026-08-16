---
title: BoxShape
slug: BoxShape-enum
---

绘制 [Border] 或 [BoxDecoration] 时所使用的形状。

如果需要在不同形状之间进行插值或做动画，建议直接使用 [ShapeBorder] 子类（配合 [ShapeDecoration]），而不要使用 [BoxShape] 和 [Border]。[Border] 类无法在不同形状之间进行插值。

## 枚举值

### rectangle

一个轴对齐的矩形，可选带圆角。

圆角的大小（如果有）由 [BoxDecoration] 或 [Border] 等类指定的边框半径决定。此矩形的边与绘制它的盒子的边相匹配。

另请参阅：

- [RoundedRectangleBorder]，与之等效的 [ShapeBorder]。

### circle

一个圆形，居中绘制在 [Border] 或 [BoxDecoration] 所在盒子的中央。圆形的直径取盒子的宽度和高度中较短的一个，使圆形恰好接触到盒子的边缘。

另请参阅：

- [CircleBorder]，与之等效的 [ShapeBorder]。
