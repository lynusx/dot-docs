---
title: InputDecorationTheme
slug: InputDecorationTheme-class
---

定义 [InputDecorator] 的默认外观。

后代组件通过 [InputDecorationTheme.of] 获取当前主题的 [InputDecorationThemeData]。当组件使用 [InputDecorationTheme.of] 时，如果主题之后发生变化，组件会自动重建。

另请参阅：

- [InputDecorationThemeData]，描述输入装饰主题的实际配置。
- [ThemeData.inputDecorationTheme]，将输入装饰主题指定为整体 Material 主题的一部分。

## 构造函数

### new

```dart
const InputDecorationTheme({
  super.key,
  TextStyle? labelStyle,
  TextStyle? floatingLabelStyle,
  TextStyle? helperStyle,
  int? helperMaxLines,
  TextStyle? hintStyle,
  Duration? hintFadeDuration,
  int? hintMaxLines,
  TextStyle? errorStyle,
  int? errorMaxLines,
  FloatingLabelBehavior? floatingLabelBehavior,
  FloatingLabelAlignment? floatingLabelAlignment,
  bool? isDense,
  EdgeInsetsGeometry? contentPadding,
  bool? isCollapsed,
  Color? iconColor,
  TextStyle? prefixStyle,
  Color? prefixIconColor,
  BoxConstraints? prefixIconConstraints,
  TextStyle? suffixStyle,
  Color? suffixIconColor,
  BoxConstraints? suffixIconConstraints,
  TextStyle? counterStyle,
  bool? filled,
  Color? fillColor,
  BorderSide? activeIndicatorBorder,
  BorderSide? outlineBorder,
  Color? focusColor,
  Color? hoverColor,
  InputBorder? errorBorder,
  InputBorder? focusedBorder,
  InputBorder? focusedErrorBorder,
  InputBorder? disabledBorder,
  InputBorder? enabledBorder,
  InputBorder? border,
  bool? alignLabelWithHint,
  BoxConstraints? constraints,
  VisualDensity? visualDensity,
  InputDecorationThemeData? data,
  Widget? child,
})
```

创建一个 [InputDecorationTheme]，用于控制其后代 [InputDecorator] 的视觉参数。

## 静态方法

### of

```dart
InputDecorationThemeData of(BuildContext context)
```

根据给定的构建上下文，返回最近的 [InputDecorationThemeData] 实例。

如果没有外层的 [InputDecorationTheme] 组件，则使用 [ThemeData.inputDecorationTheme]。

典型用法如下：

```dart
InputDecorationThemeData theme = InputDecorationTheme.of(context);
```

## 实例属性

### activeIndicatorBorder

no setter
带有 `color` 和 `weight` 的 UnderlineInputBorder 的边框边。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.activeIndicatorBorder] 属性。

### alignLabelWithHint

no setter
覆盖 [InputDecoration.alignLabelWithHint] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.alignLabelWithHint] 属性。

### border

no setter
覆盖 [InputDecoration.border] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.border] 属性。

### constraints

no setter
覆盖 [InputDecoration.constraints] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.constraints] 属性。

### contentPadding

no setter
覆盖 [InputDecoration.contentPadding] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.contentPadding] 属性。

### counterStyle

no setter
覆盖 [InputDecoration.counterStyle] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.counterStyle] 属性。

### data

no setter
用于所有后代 [TabBar] 组件的属性。

### disabledBorder

no setter
覆盖 [InputDecoration.disabledBorder] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.disabledBorder] 属性。

### enabledBorder

no setter
覆盖 [InputDecoration.enabledBorder] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.enabledBorder] 属性。

### errorBorder

no setter
覆盖 [InputDecoration.errorBorder] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.errorBorder] 属性。

### errorMaxLines

no setter
覆盖 [InputDecoration.errorMaxLines] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.errorMaxLines] 属性。

### errorStyle

no setter
覆盖 [InputDecoration.errorStyle] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.errorStyle] 属性。

### fillColor

no setter
覆盖 [InputDecoration.fillColor] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.fillColor] 属性。

### filled

no setter
覆盖 [InputDecoration.filled] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.filled] 属性。

### floatingLabelAlignment

no setter
覆盖 [InputDecoration.floatingLabelAlignment] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.floatingLabelAlignment] 属性。

### floatingLabelBehavior

no setter
覆盖 [InputDecoration.floatingLabelBehavior] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.floatingLabelBehavior] 属性。

### floatingLabelStyle

no setter
覆盖 [InputDecoration.floatingLabelStyle] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.floatingLabelStyle] 属性。

### focusColor

no setter
覆盖 [InputDecoration.focusColor] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.focusColor] 属性。

### focusedBorder

no setter
覆盖 [InputDecoration.focusedBorder] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.focusedBorder] 属性。

### focusedErrorBorder

no setter
覆盖 [InputDecoration.focusedErrorBorder] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.focusedErrorBorder] 属性。

### helperMaxLines

no setter
覆盖 [InputDecoration.helperMaxLines] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.helperMaxLines] 属性。

### helperStyle

no setter
覆盖 [InputDecoration.floatingLabelStyle] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.helperStyle] 属性。

### hintFadeDuration

no setter
覆盖 [InputDecoration.hintFadeDuration] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.hintFadeDuration] 属性。

### hintMaxLines

no setter
覆盖 [InputDecoration.hintMaxLines] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.hintMaxLines] 属性。

### hintStyle

no setter
覆盖 [InputDecoration.hintStyle] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.hintStyle] 属性。

### hoverColor

no setter
覆盖 [InputDecoration.hoverColor] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.hoverColor] 属性。

### iconColor

no setter
覆盖 [InputDecoration.iconColor] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.iconColor] 属性。

### isCollapsed

no setter
覆盖 [InputDecoration.isCollapsed] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.isCollapsed] 属性。

### isDense

no setter
覆盖 [InputDecoration.isDense] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.isDense] 属性。

### labelStyle

no setter
覆盖 [InputDecoration.labelStyle] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.labelStyle] 属性。

### outlineBorder

no setter
带有 `color` 和 `weight` 的 OutlineInputBorder 的边框边。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.outlineBorder] 属性。

### prefixIconColor

no setter
覆盖 [InputDecoration.prefixIconColor] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.prefixIconColor] 属性。

### prefixIconConstraints

no setter
覆盖 [InputDecoration.prefixIconConstraints] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.prefixIconConstraints] 属性。

### prefixStyle

no setter
覆盖 [InputDecoration.prefixStyle] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.prefixStyle] 属性。

### suffixIconColor

no setter
覆盖 [InputDecoration.suffixIconColor] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.suffixIconColor] 属性。

### suffixIconConstraints

no setter
覆盖 [InputDecoration.suffixIconConstraints] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.suffixIconConstraints] 属性。

### suffixStyle

no setter
覆盖 [InputDecoration.suffixStyle] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.suffixStyle] 属性。

### visualDensity

no setter
覆盖 [InputDecoration.visualDensity] 的默认值。

此属性已过时，将在未来版本中被废弃：请改用 [data] 中的 [InputDecorationThemeData.visualDensity] 属性。

## 实例方法

### copyWith

```dart
InputDecorationTheme copyWith({
  TextStyle? labelStyle,
  TextStyle? floatingLabelStyle,
  TextStyle? helperStyle,
  int? helperMaxLines,
  TextStyle? hintStyle,
  Duration? hintFadeDuration,
  int? hintMaxLines,
  TextStyle? errorStyle,
  int? errorMaxLines,
  FloatingLabelBehavior? floatingLabelBehavior,
  FloatingLabelAlignment? floatingLabelAlignment,
  bool? isDense,
  EdgeInsetsGeometry? contentPadding,
  bool? isCollapsed,
  Color? iconColor,
  TextStyle? prefixStyle,
  Color? prefixIconColor,
  BoxConstraints? prefixIconConstraints,
  TextStyle? suffixStyle,
  Color? suffixIconColor,
  BoxConstraints? suffixIconConstraints,
  TextStyle? counterStyle,
  bool? filled,
  Color? fillColor,
  BorderSide? activeIndicatorBorder,
  BorderSide? outlineBorder,
  Color? focusColor,
  Color? hoverColor,
  InputBorder? errorBorder,
  InputBorder? focusedBorder,
  InputBorder? focusedErrorBorder,
  InputBorder? disabledBorder,
  InputBorder? enabledBorder,
  InputBorder? border,
  bool? alignLabelWithHint,
  BoxConstraints? constraints,
  VisualDensity? visualDensity,
})
```

创建此对象的副本，并将给定字段替换为新值。

此方法已过时，将在未来版本中被废弃：请改用 [InputDecorationThemeData.copyWith]。

### merge

```dart
InputDecorationTheme merge(InputDecorationTheme? other)
```

返回此 InputDecorationTheme 的副本，其中给定 InputDecorationTheme 里的非空字段会覆盖此 InputDecorationTheme 中相应的可空字段。

InputDecorationTheme 中的非可空字段（例如 [floatingLabelBehavior]、[isDense]、[isCollapsed]、[filled] 和 [alignLabelWithHint]）不能被覆盖。

换言之，提供的 [InputDecorationTheme] 的字段会用于填充此 InputDecorationTheme 中未指定的可空字段。
