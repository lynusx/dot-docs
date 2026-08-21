---
title: DatePickerTheme
slug: DatePickerTheme-class
---

一个继承组件（`InheritedWidget`），用于为该组件子树中的 [DatePickerDialog] 定义视觉属性。

此处指定的值将用于 [DatePickerDialog] 中未被显式赋予非空值的属性。

## 构造函数

### new

```dart
const DatePickerTheme({
  super.key,
  required DatePickerThemeData data,
  required super.child,
})
```

创建一个 [DatePickerTheme]，用于控制子代 [DatePickerDialog] 的视觉参数。

## 静态方法

### defaults

```dart
DatePickerThemeData defaults(BuildContext context)
```

用作日期选择器默认属性的 DatePickerThemeData。

此属性仅在周边环境的 [DatePickerTheme.of] 未指定相应属性时才会使用。

另请参阅：

- [of]：如果找不到 [DatePickerTheme] 祖先节点，将返回 [ThemeData.datePickerTheme] 中的数据，而不是返回 null。
- [maybeOf]：如果找不到 [DatePickerTheme] 祖先节点，则返回 null。

### maybeOf

```dart
DatePickerThemeData? maybeOf(BuildContext context)
```

返回包含给定上下文（context）的、最近一个此类实例中的数据（如果存在）。

如果希望在作用域内没有 [DatePickerTheme] 时也能正常处理，请使用此函数。若预期 [DatePickerThemeData] 应为非空，则优先使用 [DatePickerTheme.of]。

如果作用域内没有 [DatePickerTheme]，则此函数将返回 null。

典型用法如下：

```dart
DatePickerThemeData? theme = DatePickerTheme.maybeOf(context);
if (theme == null) {
  // 改为执行其他操作。
}
```

另请参阅：

- [of]：如果找不到 [DatePickerTheme] 祖先节点，将返回 [ThemeData.datePickerTheme] 中的数据，而不是返回 null。
- [defaults]：在没有提供其他 [DatePickerTheme] 时，返回所使用的默认属性。

### of

```dart
DatePickerThemeData of(BuildContext context)
```

返回包含给定上下文（context）的、最近一个此类实例中的 [data]。

如果作用域内没有 [DatePickerTheme]，则返回周边环境 [Theme] 中的 [ThemeData.datePickerTheme]。

典型用法如下：

```dart
DatePickerThemeData theme = DatePickerTheme.of(context);
```

另请参阅：

- [maybeOf]：如果找不到 [DatePickerTheme] 祖先节点，则返回 null。
- [defaults]：在没有提供其他 [DatePickerTheme] 时，返回所使用的默认属性。

## 实例属性

### data

指定子代 [DatePickerDialog] 组件所使用的视觉属性。
