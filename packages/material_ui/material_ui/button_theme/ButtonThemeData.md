---
title: ButtonThemeData
slug: ButtonThemeData-class
---

与 [ButtonTheme] 一起使用，配置按钮的颜色和几何形状。

此类计划在未来版本中弃用。请改用以下一种或多种按钮及其关联主题：

- [TextButton]、[TextButtonTheme]、[TextButtonThemeData]，
- [ElevatedButton]、[ElevatedButtonTheme]、[ElevatedButtonThemeData]，
- [OutlinedButton]、[OutlinedButtonTheme]、[OutlinedButtonThemeData]

可以通过 [ThemeData.buttonTheme] 将按钮主题指定为整体 Material 主题的一部分。可以用 [ButtonTheme] 覆盖 Material 主题的按钮主题数据。

## 构造函数

### new

```dart
const ButtonThemeData({
  ButtonTextTheme textTheme = ButtonTextTheme.normal,
  double minWidth = 88.0,
  double height = 36.0,
  EdgeInsetsGeometry? _padding,
  ShapeBorder? _shape,
  ButtonBarLayoutBehavior layoutBehavior = ButtonBarLayoutBehavior.padded,
  bool alignedDropdown = false,
  Color? _buttonColor,
  Color? _disabledColor,
  Color? _focusColor,
  Color? _hoverColor,
  Color? _highlightColor,
  Color? _splashColor,
  ColorScheme? colorScheme,
  MaterialTapTargetSize? _materialTapTargetSize,
})
```

创建一个可与 [ButtonTheme] 或 [ThemeData] 一起使用的按钮主题对象。

[minWidth] 和 [height] 参数必须大于或等于 0。

ButtonTheme 中带有 [MaterialButton] 参数、且方法名以 `get` 为前缀的方法，用于配置 [RawMaterialButton]。

## 实例属性

### alignedDropdown

如果为 true，则 [DropdownButton] 菜单的宽度将与按钮的宽度一致。

如果为 false（默认值），则下拉菜单会比其按钮更宽。无论哪种情况，下拉按钮都会使菜单值的前缘与菜单项所显示值的前缘对齐。

此属性仅影响 [DropdownButton] 及其菜单。

### colorScheme

一组由 13 种颜色组成的集合，可用于派生按钮主题的颜色。

此属性的添加时间比主题中那些高度特定的颜色（如 [ThemeData.highlightColor]、[ThemeData.splashColor] 等）要晚得多。

新按钮类的颜色可以完全基于 [colorScheme] 定义。在可行的情况下，现有按钮将（继续）逐步迁移到该方案。

### constraints

无设置器
一个便捷属性，以 [BoxConstraints] 对象的形式返回 [minWidth] 和 [height]。

### height

按钮的最小高度。

默认值为 36.0 逻辑像素。

### layoutBehavior

定义 [ButtonBar] 应通过最小尺寸约束还是通过内边距来确定自身尺寸。

默认值为 [ButtonBarLayoutBehavior.padded]。

### minWidth

按钮的最小宽度。

分配给按钮子组件的实际水平空间，至少为此值减去主题的水平 [padding]。

默认值为 88.0 逻辑像素。

### padding

无设置器
按钮子组件（通常是按钮标签）的内边距。

如果 [textTheme] 为 [ButtonTextTheme.primary]，则默认左右各为 24.0，否则左右各为 16.0。

另请参阅：

- [getPadding]，用于计算按钮子组件（通常是按钮标签）的内边距。

### shape

无设置器
按钮 material 的形状。

按钮的高亮和水波纹效果会被裁剪为此形状。如果按钮具有高度，则其投影也由此形状定义。

如果 [textTheme] 为 [ButtonTextTheme.primary]，则默认值为圆角半径 4.0 的圆角矩形，否则为圆角半径 2.0 的圆角矩形。

另请参阅：

- [getShape]，用于计算按钮的 [Material] 的形状。

### textTheme

定义按钮的基础颜色，以及按钮最小尺寸、内边距和形状的默认值。

尽管名称如此，此属性并非 [TextTheme]，其值也不是一组 [TextStyle] 的集合。

## 实例方法

### copyWith

```dart
ButtonThemeData copyWith({
  ButtonTextTheme? textTheme,
  ButtonBarLayoutBehavior? layoutBehavior,
  double? minWidth,
  double? height,
  EdgeInsetsGeometry? padding,
  ShapeBorder? shape,
  bool? alignedDropdown,
  Color? buttonColor,
  Color? disabledColor,
  Color? focusColor,
  Color? hoverColor,
  Color? highlightColor,
  Color? splashColor,
  ColorScheme? colorScheme,
  MaterialTapTargetSize? materialTapTargetSize,
})
```

创建此按钮主题数据对象的一个副本，并用非空的参数值替换匹配的字段。

### getAnimationDuration

```dart
Duration getAnimationDuration(MaterialButton button)
```

[button] 高亮动画的持续时间。

如果按钮的 [MaterialButton.animationDuration] 非空，则返回该值，否则返回 200ms。

### getBrightness

```dart
Brightness getBrightness(MaterialButton button)
```

[button] 的整体亮度。

如果按钮的 [MaterialButton.colorBrightness] 非空，则返回该值，否则返回颜色方案的 [ColorScheme.brightness]。

### getConstraints

```dart
BoxConstraints getConstraints(MaterialButton button)
```

定义 [button] 尺寸的 [BoxConstraints]。

默认情况下，此方法只返回 [constraints]。子类可以重写此方法，返回例如基于按钮类型计算出的值。

### getDisabledElevation

```dart
double getDisabledElevation(MaterialButton button)
```

[MaterialButton.onPressed] 为空时（即 MaterialButton.enabled 为 false 时）[button] 的高度。

如果按钮的 [MaterialButton.elevation] 非空，则返回该值。

否则，禁用状态下的高度为 0.0。

### getDisabledFillColor

```dart
Color getDisabledFillColor(MaterialButton button)
```

[MaterialButton.onPressed] 为空时（即 [MaterialButton.enabled] 为 false 时）[button] 的背景颜色。

如果按钮的 [MaterialButton.disabledColor] 非空，则返回该值。

否则，如果构造函数参数 `disabledColor` 非空，则返回该值。

否则，返回不透明度设为 0.38 的颜色方案的 [ColorScheme.onSurface] 颜色。

### getDisabledTextColor

```dart
Color getDisabledTextColor(MaterialButton button)
```

[MaterialButton.onPressed] 为空时（即 MaterialButton.enabled 为 false 时）[button] 文本和图标的前景色。

如果按钮的 [MaterialButton.disabledColor] 非空，则返回该值。否则返回不透明度设为 0.38 的颜色方案的 [ColorScheme.onSurface] 颜色。

如果 [MaterialButton.textColor] 是一个 [WidgetStateProperty<Color>]，则会将其用作 `disabledTextColor`，并在 [WidgetState.disabled] 状态下解析。

### getElevation

```dart
double getElevation(MaterialButton button)
```

[button] 处于启用状态且未被按下时的高度。

如果按钮的 [MaterialButton.elevation] 非空，则返回该值，否则为 2.0。

### getFillColor

```dart
Color? getFillColor(MaterialButton button)
```

按钮的背景填充颜色；对于没有背景颜色的按钮则为 null。

如果 [MaterialButton.color] 非空且按钮处于启用状态，则返回该值。

否则，如果 [MaterialButton.disabledColor] 非空且按钮处于禁用状态，则返回该值。

否则，填充颜色取决于 [getTextTheme] 的值。

- [ButtonTextTheme.normal] 或 [ButtonTextTheme.accent]：如果 [button] 处于启用状态，则为颜色方案的 [ColorScheme.primary] 颜色，否则为 [getDisabledFillColor] 的值。
- [ButtonTextTheme.primary]：如果 [button] 处于启用状态，则为构造函数参数 `buttonColor`（如果非空）的值，否则为颜色方案的 ColorScheme.primary 颜色。如果按钮未启用，则为不透明度 0.12 的 colorScheme 的 [ColorScheme.onSurface] 颜色。

### getFocusColor

```dart
Color getFocusColor(MaterialButton button)
```

按钮获得输入焦点时的填充颜色。

如果按钮的 [MaterialButton.focusColor] 非空，则返回该值。否则焦点颜色取决于 [getTextTheme]：

- [ButtonTextTheme.normal]、[ButtonTextTheme.accent]：如果构造函数参数 `focusColor` 非空，则返回该值，否则返回不透明度 0.12 的 [getTextColor] 的值。
- [ButtonTextTheme.primary]：返回 [Colors.transparent]。

### getFocusElevation

```dart
double getFocusElevation(MaterialButton button)
```

[button] 处于启用状态且拥有焦点时的高度。

如果按钮的 [MaterialButton.focusElevation] 非空，则返回该值，否则高亮高度为 4.0。

### getHighlightColor

```dart
Color getHighlightColor(MaterialButton button)
```

[button] 被按下时出现的叠加层颜色。

如果按钮的 [MaterialButton.highlightColor] 非空，则返回该值。否则高亮颜色取决于 [getTextTheme]：

- [ButtonTextTheme.normal]、[ButtonTextTheme.accent]：如果构造函数参数 `highlightColor` 非空，则返回该值，否则返回不透明度 0.16 的 [getTextColor] 的值。
- [ButtonTextTheme.primary]：返回 [Colors.transparent]。

### getHighlightElevation

```dart
double getHighlightElevation(MaterialButton button)
```

[button] 处于启用状态且已被按下时的高度。

如果按钮的 [MaterialButton.highlightElevation] 非空，则返回该值，否则高亮高度为 8.0。

### getHoverColor

```dart
Color getHoverColor(MaterialButton button)
```

按钮获得输入焦点时的填充颜色。

如果按钮的 [MaterialButton.focusColor] 非空，则返回该值。否则焦点颜色取决于 [getTextTheme]：

- [ButtonTextTheme.normal]、[ButtonTextTheme.accent]、[ButtonTextTheme.primary]：如果构造函数参数 `focusColor` 非空，则返回该值，否则返回不透明度 0.04 的 [getTextColor] 的值。

### getHoverElevation

```dart
double getHoverElevation(MaterialButton button)
```

[button] 处于启用状态且拥有焦点时的高度。

如果按钮的 [MaterialButton.hoverElevation] 非空，则返回该值，否则高亮高度为 4.0。

### getMaterialTapTargetSize

```dart
MaterialTapTargetSize getMaterialTapTargetSize(
  MaterialButton button,
)
```

[button] 点击目标的最小尺寸。

如果按钮的 [MaterialButton.materialTapTargetSize] 非空，则返回该值。

否则，如果构造函数参数 `materialTapTargetSize` 非空，则返回该值。

否则返回 [MaterialTapTargetSize.padded]。

### getPadding

```dart
EdgeInsetsGeometry getPadding(MaterialButton button)
```

[button] 子组件（通常是按钮标签）的内边距。

如果按钮的 [MaterialButton.padding] 非空，则返回该值，否则，如果构造函数参数 `padding` 非空，则返回该值。

否则，如果 [getTextTheme] 为 [ButtonTextTheme.primary]，则返回左右各 24.0 的水平内边距，否则返回左右各 16.0 的水平内边距。

### getShape

```dart
ShapeBorder getShape(MaterialButton button)
```

[button] 的 [Material] 的形状。

如果按钮的 [MaterialButton.shape] 非空，则返回该值，否则返回 [shape]。

### getSplashColor

```dart
Color getSplashColor(MaterialButton button)
```

（启用状态下的）[button] 被点按时出现的水波纹叠加层颜色。

如果按钮的 [MaterialButton.splashColor] 非空，则返回该值。

否则，如果构造函数参数 `splashColor` 非空，则返回该值。

否则，如果构造函数参数 `splashColor` 非空且 [getTextTheme] 不是 [ButtonTextTheme.primary]，则返回该值。

否则，返回不透明度 0.12 的 [getTextColor]。

### getTextColor

```dart
Color getTextColor(MaterialButton button)
```

[button] 文本和图标的前景色。

如果 [button] 未处于 [MaterialButton.enabled] 状态，则返回 [getDisabledTextColor] 的值。如果按钮处于启用状态且 [MaterialButton.textColor] 非空，则返回 [MaterialButton.textColor]。

否则，文本颜色取决于 [getTextTheme] 和 [getBrightness] 的值。

- [ButtonTextTheme.normal]：如果 [getBrightness] 解析为 [Brightness.dark]，则使用 [Colors.white]；如果解析为 [Brightness.light]，则使用 [Colors.black87]。
- [ButtonTextTheme.accent]：[colorScheme] 的 [ColorScheme.secondary]。
- [ButtonTextTheme.primary]：如果 [getFillColor] 为深色，则为 [Colors.white]，否则为 [Colors.black]。

### getTextTheme

```dart
ButtonTextTheme getTextTheme(MaterialButton button)
```

定义 [button] 的基础颜色，以及按钮最小尺寸、内边距和形状的默认值。

尽管名称如此，此属性并非用于按钮文本 [TextStyle] 的、其 [TextTheme.labelLarge] 会被使用的那个 [TextTheme]。
