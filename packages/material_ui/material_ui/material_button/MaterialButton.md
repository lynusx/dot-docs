---
title: MaterialButton
slug: MaterialButton-class
---

一个用于构建 Material 按钮的工具类，此类按钮依赖于所处环境中的 [ButtonTheme] 和 [Theme]。

此类计划在未来版本中弃用。请改用以下一种或多种按钮及其关联主题：

- [TextButton]、[TextButtonTheme]、[TextButtonThemeData]，
- [ElevatedButton]、[ElevatedButtonTheme]、[ElevatedButtonThemeData]，
- [OutlinedButton]、[OutlinedButtonTheme]、[OutlinedButtonThemeData]，
- [FilledButton]、[FilledButtonTheme]、[FilledButtonThemeData]

如有需要，按钮的大小会扩展以适配子组件。

如果 MaterialButton 的 [onPressed] 和 [onLongPress] 回调均为 null，该按钮将被禁用。要让按钮处于可用状态，请确保为 [onPressed] 或 [onLongPress] 传入非空值。

如果想直接创建按钮而不继承主题默认值，请使用 [RawMaterialButton]。

如果只想要点击时的水波纹效果而不想使用按钮，可以考虑直接使用 [InkWell]。

另请参阅：

- [IconButton]，用于创建包含图标而非文本的按钮。

## 构造函数

### new

```dart
const MaterialButton({
  super.key,
  required VoidCallback? onPressed,
  VoidCallback? onLongPress,
  ValueChanged<bool>? onHighlightChanged,
  MouseCursor? mouseCursor,
  ButtonTextTheme? textTheme,
  Color? textColor,
  Color? disabledTextColor,
  Color? color,
  Color? disabledColor,
  Color? focusColor,
  Color? hoverColor,
  Color? highlightColor,
  Color? splashColor,
  Brightness? colorBrightness,
  double? elevation,
  double? focusElevation,
  double? hoverElevation,
  double? highlightElevation,
  double? disabledElevation,
  EdgeInsetsGeometry? padding,
  VisualDensity? visualDensity,
  ShapeBorder? shape,
  Clip clipBehavior = Clip.none,
  FocusNode? focusNode,
  bool autofocus = false,
  MaterialTapTargetSize? materialTapTargetSize,
  Duration? animationDuration,
  double? minWidth,
  double? height,
  bool enableFeedback = true,
  Widget? child,
})
```

创建一个 Material Design 按钮。

要创建自定义的 Material 按钮，可以考虑使用 [TextButton]、[ElevatedButton] 或 [OutlinedButton]。

如果指定了 [elevation]、[hoverElevation]、[focusElevation]、[highlightElevation] 和 [disabledElevation] 参数，它们的值必须是非负数。

## 实例属性

### animationDuration

定义 [shape] 和 [elevation] 变化动画的持续时间。

默认值为 [kThemeChangeDuration]。

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### child

按钮的标签。

通常是一个全部大写文字的 [Text] 组件。

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

默认值为 [Clip.none]。

### color

按钮处于默认（未按下、[enabled]）状态时，由其 [Material] 显示的填充颜色。

另请参阅：

- [disabledColor]——按钮被禁用时的填充颜色。

### colorBrightness

此按钮所使用的主题明暗模式。

默认使用主题的明暗模式 [ThemeData.brightness]。设置此值会根据 [ButtonThemeData.getTextColor] 决定按钮文本的颜色。

另请参阅：

- [ButtonTextTheme]，使用 [Brightness] 决定文本颜色。

### disabledColor

按钮被禁用时的填充颜色。

此颜色的默认值为主题的禁用颜色 [ThemeData.disabledColor]。

另请参阅：

- [color]——按钮处于 [enabled] 状态时的填充颜色。

### disabledElevation

按钮未处于 [enabled] 状态时，其 [Material] 相对于父组件的阴影高度（elevation）。

默认值为 0.0。此值始终为非负数。

另请参阅：

- [elevation]，默认的阴影高度。
- [highlightElevation]，按钮被按下时的阴影高度。

### disabledTextColor

按钮被禁用时其文本所使用的颜色。

按钮的 [Material.textStyle] 会采用当前主题的按钮文本样式（[ThemeData.textTheme] 中的 [TextTheme.labelLarge]），并配置为此颜色。

默认值为主题的禁用颜色 [ThemeData.disabledColor]。

如果 [textColor] 是一个 [WidgetStateProperty<Color>]，则 [disabledTextColor] 将被忽略。

另请参阅：

- [textColor]——按钮处于 [enabled] 状态时其文本所使用的颜色。

### elevation

此按钮相对于其父组件所处的 z 轴坐标。

用于控制凸起按钮下方阴影的大小。

默认值为 2，是凸起按钮的适当阴影高度。此值始终为非负数。

另请参阅：

- [TextButton]，一种没有阴影高度和填充颜色的按钮。
- [focusElevation]，按钮获得焦点时的阴影高度。
- [hoverElevation]，指针悬停在按钮上方时的阴影高度。
- [disabledElevation]，按钮被禁用时的阴影高度。
- [highlightElevation]，按钮被按下时的阴影高度。

### enableFeedback

检测到的手势是否应提供声音和（或）触感反馈。

例如在 Android 上，启用反馈后点击会产生咔哒声，长按会产生短促振动。

另请参阅：

- [Feedback]，用于为特定操作提供平台专属的反馈。

### enabled

无 setter
此按钮是启用还是禁用状态。

按钮默认是禁用的。要启用一个按钮，请将其 [onPressed] 或 [onLongPress] 属性设为非空值。

### focusColor

按钮获得输入焦点时，其 [Material] 的填充颜色。

按钮获得输入焦点时会改变焦点颜色，该颜色显示在按钮子组件的下方。

### focusElevation

按钮处于 [enabled] 状态且获得输入焦点时，其 [Material] 的阴影高度。

默认值为 4.0。此值始终为非负数。

另请参阅：

- [elevation]，默认的阴影高度。
- [hoverElevation]，指针悬停在按钮上方时的阴影高度。
- [disabledElevation]，按钮被禁用时的阴影高度。
- [highlightElevation]，按钮被按下时的阴影高度。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### height

按钮的垂直方向尺寸。

默认使用当前 [ButtonTheme] 中的值。

### highlightColor

按钮 [InkWell] 的高亮颜色。

高亮表示按钮正被按下。它显示在按钮子组件的上方，迅速扩散填满整个按钮，然后逐渐消失。

如果 [textTheme] 为 [ButtonTextTheme.primary]，默认的高亮颜色为透明（也就是说不会显示高亮效果）。否则，使用当前主题的高亮颜色 [ThemeData.highlightColor]。

### highlightElevation

按钮处于 [enabled] 状态且被按下时，其 [Material] 相对于父组件的阴影高度。

用于控制按钮下方阴影的大小。当按钮内发生按下手势时，其 [InkWell] 会显示一个 [highlightColor] "高亮"效果。

默认值为 8.0。此值始终为非负数。

另请参阅：

- [elevation]，默认的阴影高度。
- [focusElevation]，按钮获得焦点时的阴影高度。
- [hoverElevation]，指针悬停在按钮上方时的阴影高度。
- [disabledElevation]，按钮被禁用时的阴影高度。

### hoverColor

指针悬停在按钮上方时，其 [Material] 的填充颜色。

指针悬停在按钮上方时按钮会改变填充颜色，该颜色显示在按钮子组件的下方。

### hoverElevation

按钮处于 [enabled] 状态且指针悬停在其上方时，其 [Material] 的阴影高度。

默认值为 4.0。此值始终为非负数。

另请参阅：

- [elevation]，默认的阴影高度。
- [focusElevation]，按钮获得焦点时的阴影高度。
- [disabledElevation]，按钮被禁用时的阴影高度。
- [highlightElevation]，按钮被按下时的阴影高度。

### materialTapTargetSize

配置点击目标的最小尺寸。

默认使用 [ThemeData.materialTapTargetSize]。

另请参阅：

- [MaterialTapTargetSize]，了解此属性如何影响点击目标。

### minWidth

按钮占据的最小水平方向尺寸。

默认使用当前 [ButtonTheme] 中的值。

### mouseCursor

{@macro material_ui.RawMaterialButton.mouseCursor}

如果此属性为 null，则使用 [WidgetStateMouseCursor.adaptiveClickable]。

### onHighlightChanged

由底层 [InkWell] 组件的 [InkWell.onHighlightChanged] 回调调用。

如果 [onPressed] 在手势进行过程中从 null 变为非空，此回调可能会在构建阶段被触发（此时不允许调用 [State.setState]）。

### onLongPress

按钮被长按时调用的回调。

如果此回调和 [onPressed] 均为 null，按钮将被禁用。

另请参阅：

- [enabled]，按钮启用时为 true。

### onPressed

按钮被点击或以其他方式激活时调用的回调。

如果此回调和 [onLongPress] 均为 null，按钮将被禁用。

另请参阅：

- [enabled]，按钮启用时为 true。

### padding

按钮 [child] 的内边距。

默认使用当前 [ButtonTheme] 中的值，即 [ButtonThemeData.padding]。

### shape

按钮 [Material] 的形状。

按钮的高亮和水波纹会按此形状裁剪。如果按钮具有阴影高度，其投影也由此形状决定。

默认使用当前 [ButtonTheme] 中的值，即 [ButtonThemeData.shape]。

### splashColor

按钮 [InkWell] 的水波纹颜色。

墨水水波纹表示按钮已被触摸。它显示在按钮子组件的上方，从触摸发生的位置开始以扩大的圆形扩散。

默认的水波纹颜色为当前主题的水波纹颜色 [ThemeData.splashColor]。

水波纹的外观可以通过主题的水波纹工厂 [ThemeData.splashFactory] 进行配置。

### textColor

此按钮文本所使用的颜色。

按钮的 [Material.textStyle] 会采用当前主题的按钮文本样式（[ThemeData.textTheme] 中的 [TextTheme.labelLarge]），并配置为此颜色。

默认文本颜色取决于按钮主题的文本主题 [ButtonThemeData.textTheme]。

如果 [textColor] 是一个 [WidgetStateProperty<Color>]，则 [disabledTextColor] 将被忽略。

另请参阅：

- [disabledTextColor]，按钮被禁用时其文本所使用的颜色。

### textTheme

定义按钮的基础颜色，以及按钮最小尺寸、内边距和形状的默认值。

默认使用 `ButtonTheme.of(context).textTheme`。

### visualDensity

定义按钮布局的紧凑程度。

{@macro material_ui.themedata.visualDensity}

另请参阅：

- [ThemeData.visualDensity]，用于为 [Theme] 内的所有组件指定 [visualDensity]。
