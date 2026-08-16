---
title: ListWheelChildBuilderDelegate
slug: ListWheelChildBuilderDelegate-class
---

一个通过构建器回调为 [ListWheelScrollView] 提供子项的委托（delegate）。

[ListWheelScrollView] 会惰性构造其子项，以避免创建超出 [Viewport] 可见范围的子项。该委托通过 [IndexedWidgetBuilder] 回调提供子项，因此子项无需在显示前就被构建。

## 构造函数

### new

```dart
ListWheelChildBuilderDelegate({
  required NullableIndexedWidgetBuilder builder,
  int? childCount,
})
```

通过构建器回调构造该委托。

## 实例属性

### builder

惰性调用以构建子项。

### childCount

{@template flutter.widgets.ListWheelChildBuilderDelegate.childCount}
如果非空，[childCount] 表示可提供的最大子项数量，子项的可用索引范围是 0 到 [childCount] - 1。

如果为空，则上下限未知。但 [builder] 必须为一段连续的区间提供子项。如果 builder 在某个索引处返回 null，该区间就在此处终止。
{@endtemplate}
