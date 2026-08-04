---
title: TableCellVerticalAlignment
slug: TableCellVerticalAlignment-enum
---

Vertical alignment options for cells in [RenderTable] objects.

This is specified using [TableCellParentData] objects on the [RenderObject.parentData] of the children of the [RenderTable].

## 枚举值

### top
Cells with this alignment are placed with their top at the top of the row.

### middle
Cells with this alignment are vertically centered in the row.

### bottom
Cells with this alignment are placed with their bottom at the bottom of the row.

### baseline
Cells with this alignment are aligned such that they all share the same baseline. Cells with no baseline are top-aligned instead. The baseline used is specified by [RenderTable.textBaseline]. It is not valid to use the baseline value if [RenderTable.textBaseline] is not specified.

This vertical alignment is relatively expensive because it causes the table to compute the baseline for each cell in the row.

### fill
Cells with this alignment are sized to be as tall as the row, then made to fit the row. If all the cells have this alignment, then the row will have zero height.

### intrinsicHeight
Cells with this alignment are sized to be the same height as the tallest cell in the row.

