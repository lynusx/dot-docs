---
title: TableCellVerticalAlignment
slug: TableCellVerticalAlignment-enum
---

[RenderTable] 对象中单元格的垂直对齐选项。

此设置通过 [RenderTable] 子组件的 [RenderObject.parentData] 上的 [TableCellParentData] 对象指定。

## 枚举值

### top

使用此对齐方式的单元格，其顶部与行的顶部对齐放置。

### middle

使用此对齐方式的单元格在行内垂直居中。

### bottom

使用此对齐方式的单元格，其底部与行的底部对齐放置。

### baseline

使用此对齐方式的单元格会对齐，使它们共享同一条基线。没有基线的单元格则改为顶部对齐。所使用的基线由 [RenderTable.textBaseline] 指定。如果未指定 [RenderTable.textBaseline]，则不能使用 baseline 取值。

这种垂直对齐方式开销相对较大，因为它会导致表格为该行中的每个单元格计算基线。

### fill

使用此对齐方式的单元格会被设为与该行等高，然后调整以适配该行。如果该行所有单元格都使用此对齐方式，则该行高度将为零。

### intrinsicHeight

使用此对齐方式的单元格会被设为与该行中最高单元格相同的高度。
