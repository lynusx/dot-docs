---
title: RawMaterialButton
slug: RawMaterialButton-class
---

基于 [Semantics]、[Material] 和 [InkWell] 组件创建一个按钮。

此类不使用当前的 [Theme] 或 [ButtonTheme] 来计算未指定参数的默认值。它旨在用于自定义 Material 按钮，这些按钮可以选择性地整合来自主题或应用程序特定来源的默认值。

此类计划在未来版本中被弃用，请参阅 [ButtonStyleButton]——它是 [ElevatedButton]、[FilledButton]、[OutlinedButton] 和 [TextButton] 的基类。

另请参阅：

- [ElevatedButton]，一个填充按钮，其 Material 在被按下时会产生高度提升效果。
- [FilledButton]，一个填充按钮，按下时不会产生高度提升效果。
- [FilledButton.tonal]，一种使用次要填充颜色的填充按钮变体。
- [OutlinedButton]，一个带有描边边框、没有填充颜色的按钮。
- [TextButton]，一个没有边框和填充颜色的按钮。

## 构造函数

### new

```dart
const RawMaterialButton({
  super.key,
  required VoidCallback? onPressed,
  VoidCallback? onLongPress,
  ValueChanged<bool>? onHighlightChanged,
  MouseCursor? mouseCursor,
  TextStyle? textStyle,
  Color? fillColor,
  Color? focusColor,
  Color? hoverColor,
  Color? highlightColor,
  Color? splashColor,
  double elevation = 2.0,
  double focusElevation = 4.0,
  double hoverElevation = 4.0,
  double highlightElevation = 8.0,
  double disabledElevation = 0.0,
  EdgeInsetsGeometry padding = EdgeInsets.zero,
  VisualDensity visualDensity = VisualDensity.standard,
  BoxConstraints constraints = const BoxConstraints(
    minWidth: 88.0,
    minHeight: 36.0,
  ),
  ShapeBorder shape = const RoundedRectangleBorder(),
  Duration animationDuration = kThemeChangeDuration,
  Clip clipBehavior = Clip.none,
  FocusNode? focusNode,
  bool autofocus = false,
  MaterialTapTargetSize? materialTapTargetSize,
  Widget? child,
  bool enableFeedback = true,
})
```

基于 [Semantics]、[Material] 和 [InkWell] 组件创建一个按钮。

[elevation]、[focusElevation]、[hoverElevation]、[highlightElevation] 和 [disabledElevation] 参数必须为非负数。

## 实例属性

### animationDuration

定义 [shape] 和 [elevation] 动画变化的持续时间。

默认值为 [kThemeChangeDuration]。

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### child

通常是按钮的标签。

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

默认为 [Clip.none]。

### constraints

定义按钮的大小。

通常用于约束按钮的最小尺寸。

### disabledElevation

按钮未处于 [enabled] 状态时，其 [Material] 的高度提升值。

默认为 0.0。该值始终为非负数。

另请参阅：

- [elevation]，默认的高度提升值。
- [hoverElevation]，指针悬停在按钮上时的高度提升值。
- [focusElevation]，按钮获得焦点时的高度提升值。
- [highlightElevation]，按钮被按下时的高度提升值。

### elevation

按钮处于 [enabled] 状态但未被按下时，其 [Material] 的高度提升值。

默认为 2.0。该值始终为非负数。

另请参阅：

- [highlightElevation]，默认的高度提升值。
- [hoverElevation]，指针悬停在按钮上时的高度提升值。
- [focusElevation]，按钮获得焦点时的高度提升值。
- [disabledElevation]，按钮被禁用时的高度提升值。

### enableFeedback

检测到的手势是否应提供声音和/或触觉反馈。

例如在 Android 上，启用反馈后，点击会发出咔嗒声，长按会产生一次短暂的振动。

另请参阅：

- [Feedback]，用于为特定操作提供平台特定的反馈。

### enabled

no setter
按钮是启用还是禁用。

按钮默认是禁用的。要启用按钮，需将其 [onPressed] 或 [onLongPress] 属性设置为非空值。

### fillColor

按钮 [Material] 的颜色。

### focusColor

按钮获得输入焦点时，其 [Material] 的颜色。

### focusElevation

按钮处于 [enabled] 状态并获得输入焦点时，其 [Material] 的高度提升值。

默认为 4.0。该值始终为非负数。

如果按钮处于 [enabled] 状态并且正被按下（处于高亮状态），或有鼠标指针悬停在按钮上，那么 [hoverElevation] 和 [highlightElevation] 的优先级高于 [focusElevation]。

另请参阅：

- [elevation]，默认的高度提升值。
- [hoverElevation]，指针悬停在按钮上时的高度提升值。
- [disabledElevation]，按钮被禁用时的高度提升值。
- [highlightElevation]，按钮被按下时的高度提升值。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### highlightColor

按钮 [InkWell] 的高亮颜色。

### highlightElevation

按钮处于 [enabled] 状态并被按下时，其 [Material] 的高度提升值。

默认为 8.0。该值始终为非负数。

另请参阅：

- [elevation]，默认的高度提升值。
- [hoverElevation]，指针悬停在按钮上时的高度提升值。
- [focusElevation]，按钮获得焦点时的高度提升值。
- [disabledElevation]，按钮被禁用时的高度提升值。

### hoverColor

有指针悬停在按钮上时，其 [Material] 的颜色。

### hoverElevation

按钮处于 [enabled] 状态并有指针悬停在其上时，其 [Material] 的高度提升值。

默认为 4.0。该值始终为非负数。

如果按钮处于 [enabled] 状态并且正被按下（处于高亮状态），那么 [highlightElevation] 的优先级高于 [hoverElevation]。

另请参阅：

- [elevation]，默认的高度提升值。
- [focusElevation]，按钮获得焦点时的高度提升值。
- [disabledElevation]，按钮被禁用时的高度提升值。
- [highlightElevation]，按钮被按下时的高度提升值。

### materialTapTargetSize

配置点击目标区域的最小尺寸。

默认为 [MaterialTapTargetSize.padded]。

另请参阅：

- [MaterialTapTargetSize]，描述这一设置如何影响点击目标区域。

### mouseCursor

{@template material_ui.RawMaterialButton.mouseCursor}
鼠标指针进入或悬停在按钮上时使用的光标样式。

如果 [mouseCursor] 是一个 [WidgetStateMouseCursor]，则会使用 [WidgetStateProperty.resolve] 针对以下 [WidgetState] 进行解析：

- [WidgetState.pressed]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。
  {@endtemplate}

如果此属性为空，则使用 [WidgetStateMouseCursor.adaptiveClickable]。

### onHighlightChanged

由底层 [InkWell] 组件的 [InkWell.onHighlightChanged] 回调调用。

如果在手势进行过程中 [onPressed] 从 null 变为非空，此回调可能会在构建阶段触发（此时不允许调用 [State.setState]）。

### onLongPress

按钮被长按时调用。

如果此回调和 [onPressed] 均为空，按钮将被禁用。

另请参阅：

- [enabled]，按钮启用时为 true。

### onPressed

按钮被点击或以其他方式激活时调用。

如果此回调和 [onLongPress] 均为空，按钮将被禁用。

另请参阅：

- [enabled]，按钮启用时为 true。

### padding

按钮 [child] 的内边距。

### shape

按钮 [Material] 的形状。

按钮的高亮效果和水波纹效果会被裁剪成此形状。如果按钮具有高度提升值，那么其投影也由此形状决定。

如果 [shape] 是一个 [WidgetStateProperty<ShapeBorder>]，则会使用 [WidgetStateProperty.resolve] 针对以下 [WidgetState] 进行解析：

- [WidgetState.pressed]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。

### splashColor

按钮 [InkWell] 的水波纹颜色。

### textStyle

通过 [Material.textStyle] 为按钮的 [child] 定义默认文本样式。

如果 [TextStyle.color] 是一个 [WidgetStateProperty<Color>]，则会使用 [WidgetStateProperty.resolve] 针对以下 [WidgetState] 进行解析：

- [WidgetState.pressed]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。

### visualDensity

定义按钮布局的紧凑程度。

{@macro material_ui.themedata.visualDensity}

另请参阅：

- [ThemeData.visualDensity]，为 [Theme] 内的所有组件指定 [visualDensity]。
</content>
