---
title: ButtonTheme
slug: ButtonTheme-class
---

与 [ButtonThemeData] 一起使用，配置按钮的颜色和几何形状。

此类计划在未来版本中弃用。请改用以下一种或多种按钮及其关联主题：

- [ElevatedButton]、[ElevatedButtonTheme]、[ElevatedButtonThemeData]，
- [FilledButton]、[FilledButtonTheme]、[FilledButtonThemeData]，
- [OutlinedButton]、[OutlinedButtonTheme]、[OutlinedButtonThemeData]
- [TextButton]、[TextButtonTheme]、[TextButtonThemeData]，

可以通过 [ThemeData.buttonTheme] 将按钮主题指定为整体 Material 主题的一部分。可以用 [ButtonTheme] 覆盖 Material 主题的按钮主题数据。

按钮的实际外观取决于按钮主题、按钮的启用状态、其高度（如有）以及整体 [Theme]。

另请参阅：

- [RawMaterialButton]，可用于配置不依赖任何继承主题的按钮。

## 构造函数

### new

```dart
ButtonTheme({
  super.key,
  ButtonTextTheme textTheme = ButtonTextTheme.normal,
  ButtonBarLayoutBehavior layoutBehavior = ButtonBarLayoutBehavior.padded,
  double minWidth = 88.0,
  double height = 36.0,
  EdgeInsetsGeometry? padding,
  ShapeBorder? shape,
  bool alignedDropdown = false,
  Color? buttonColor,
  Color? disabledColor,
  Color? focusColor,
  Color? hoverColor,
  Color? highlightColor,
  Color? splashColor,
  ColorScheme? colorScheme,
  MaterialTapTargetSize? materialTapTargetSize,
  required super.child,
})
```

创建一个按钮主题。

### fromButtonThemeData

```dart
const ButtonTheme.fromButtonThemeData({
  super.key,
  required ButtonThemeData data,
  required super.child,
})
```

根据 [data] 创建一个按钮主题。

## 静态方法

### of

```dart
ButtonThemeData of(BuildContext context)
```

从最近的祖先 [ButtonTheme] 组件中获取 [ButtonThemeData]。

典型用法如下：

```dart
ButtonThemeData theme = ButtonTheme.of(context);
```

## 实例属性

### data

指定按钮的颜色和几何形状。
