---
title: DataTableSource
slug: DataTableSource-class
---

用于为 [PaginatedDataTable] 对象获取行数据的数据源。

数据表数据源提供两项主要信息：

- 数据表中的行数（[rowCount]）。
- 每一行的数据（索引从 `0` 到 `rowCount - 1`）。

它还提供了一个监听器 API（[addListener]/[removeListener]），以便数据的使用方在数据发生变化时收到通知。当数据发生变化时，调用 [notifyListeners] 发送通知。

DataTableSource 对象应当是长期存在的，而不是随每次构建重新创建。

如果 [DataTableSource] 与支持可排序列的 [PaginatedDataTable] 一起使用（参阅 [DataColumn.onSort] 和 [PaginatedDataTable.sortColumnIndex]），则数据源报告的行必须按排序后的顺序报告。

## 实例属性

### isRowCountApproximate

no setter
用于确定 [rowCount] 是精确数字还是可能偏高的估计值。如果返回 true（即行数是近似值），且之后确切数字变得可用，则调用 [notifyListeners]。

### rowCount

no setter
用于获取要告知用户的可用行数。

如果 [isRowCountApproximate] 为 false，则此值必须是准确数字，并且 [getRow] 必须为 0 到行数减 1 范围内的所有索引返回非空值。

如果 [isRowCountApproximate] 为 true，则允许用户尝试显示的行数最多可达此 [rowCount]，且界面会指示该数字为近似值。因此，如果可能的话，行数应大于实际的行数。

如果行数发生变化，调用 [notifyListeners]。

### selectedRowCount

no setter
用于获取当前已选中的行数。

如果选中的行数发生变化，调用 [notifyListeners]。

已选中的行是指 [DataRow.selected] 属性被设为 true 的行。

## 实例方法

### getRow

```dart
DataRow? getRow(int index)
```

用于获取某一特定行的数据。

行应当带有键，以便在数据源被排序时（例如响应 [DataColumn.onSort]）能保持状态。对于给定的 [DataRow]，无论排序顺序如何，键都应保持一致（即键代表数据的身份，而非行的位置）。

[DataRow.byIndex] 构造函数提供了一种便捷方式，可为此方法的用途构造 [DataRow] 对象，而无需单独为每一行设置键。传给该构造函数的索引是底层数据的索引，这与传给 [getRow] 的 `index` 参数不同——后者代表的是*排序后*的位置。

如果给定的索引没有对应的行，或者某一行尚无可用数据，则返回 null。该行会留空，并在表格上方显示加载指示器。一旦数据可用，或一旦确定该行索引已超出表格末尾，则调用 [notifyListeners]（参阅 [rowCount]）。

如果底层数据发生变化，调用 [notifyListeners]。
</content>
