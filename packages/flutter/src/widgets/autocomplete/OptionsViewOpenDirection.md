---
title: OptionsViewOpenDirection
slug: OptionsViewOpenDirection-enum
---

选项视图浮层的打开方向。

另请参阅：

- [RawAutocomplete.optionsViewOpenDirection]，其类型就是本类型。
- [RawAutocomplete.optionsViewBuilder]，用于指定如何构建可选选项组件。
- [RawAutocomplete.fieldViewBuilder]，用于可选地指定如何构建对应的字段组件。

## 枚举值

### up

向上打开。

选项视图的下边缘会与 [RawAutocomplete.fieldViewBuilder] 构建的文本框的上边缘对齐。

### down

向下打开。

选项视图的上边缘会与 [RawAutocomplete.fieldViewBuilder] 构建的文本框的下边缘对齐。

### mostSpace

在浮层内可用空间较多的方向上打开。

可用空间的计算方式为：从文本框上边缘到浮层上边缘的距离（用于向上打开），或从文本框下边缘到浮层下边缘的距离（用于向下打开）。

如果两个方向的可用空间相同，则选项视图向下打开。
