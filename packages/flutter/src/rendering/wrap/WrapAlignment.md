---
title: WrapAlignment
slug: WrapAlignment-enum
---

[Wrap] 应如何对齐对象。

既用于在主轴方向上对齐一行内的子级，也用于在交叉轴方向上对齐各行本身。

## 枚举值

### start

将对象尽可能靠近轴的起始端放置。

如果此值用于水平方向，则必须提供 [TextDirection] 以确定起始端是左边还是右边。

如果此值用于垂直方向，则必须提供 [VerticalDirection] 以确定起始端是顶部还是底部。

### end

将对象尽可能靠近轴的末端放置。

如果此值用于水平方向，则必须提供 [TextDirection] 以确定末端是左边还是右边。

如果此值用于垂直方向，则必须提供 [VerticalDirection] 以确定末端是顶部还是底部。

### center

将对象尽可能靠近轴的中间放置。

### spaceBetween

将空余空间平均分布在各对象之间。

### spaceAround

将空余空间平均分布在各对象之间，并在第一个和最后一个对象前后各分配一半的这种空间。

### spaceEvenly

将空余空间平均分布在各对象之间，以及第一个和最后一个对象的前后。
