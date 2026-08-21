---
title: DataTableTheme
slug: DataTableTheme-class
---

将数据表格主题应用于后代 [DataTable] 组件。

后代组件通过 [DataTableTheme.of] 获取当前主题的 [DataTableTheme] 对象。当某个组件使用 [DataTableTheme.of] 时，若主题后续发生变化，该组件会自动重建。

可以通过 [ThemeData.dataTableTheme] 将数据表格主题指定为整体 Material 主题的一部分。

另请参阅：

- [DataTableThemeData]，用于描述数据表格主题的实际配置。

## 构造函数

### new

```dart
const DataTableTheme({
  super.key,
  required DataTableThemeData data,
  required super.child,
})
```

构造一个数据表格主题，用于配置所有后代 [DataTable] 组件。

## 静态方法

### of

```dart
DataTableThemeData of(BuildContext context)
```

返回最近的 [DataTableTheme] 祖先中的配置数据 [data]。如果不存在这样的祖先，则返回 [ThemeData.dataTableTheme]。应用程序可以认为返回值不会为空。

典型用法如下：

```dart
DataTableThemeData theme = DataTableTheme.of(context);
```

## 实例属性

### data

用于所有后代 [DataTable] 组件的属性。
