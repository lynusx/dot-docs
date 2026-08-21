---
title: FloatingActionButton
slug: FloatingActionButton-class
---

Material Design 风格的浮动操作按钮。

浮动操作按钮是一个悬浮于内容之上的圆形图标按钮，用于突出应用程序中的主要操作。浮动操作按钮最常用于 [Scaffold.floatingActionButton] 字段。

可在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=2uaoEDOgk_I)了解 [FloatingActionButton] 的更多信息。

每个屏幕最多使用一个浮动操作按钮。浮动操作按钮应用于"创建""分享"或"导航"等积极操作。（如果在一个 [Route] 内使用了多个浮动操作按钮，请确保每个按钮都有唯一的 [heroTag]，否则会抛出异常。）

如果 [onPressed] 回调为空，则按钮会被禁用，不再响应触摸。强烈不建议禁用浮动操作按钮，因为没有任何提示能告知用户该按钮已被禁用。如果确实需要禁用浮动操作按钮，可考虑更改其 [backgroundColor]。

<callout-box>

此示例展示了 [FloatingActionButton] 在 [Scaffold] 中的常见位置。按下该按钮会使其在 [foregroundColor]、[backgroundColor] 和 [shape] 上循环切换几种变化。按钮会自动为这些视觉参数之间的切换添加过渡动画。

{@macro material_ui.dartpad_guide}

{@example /example/lib/floating_action_button/floating_action_button.0.dart#body}

</callout-box>

<callout-box>

此示例展示了 [FloatingActionButton] 组件的所有变体，具体说明参见：https://m3.material.io/components/floating-action-button/overview。

{@macro material_ui.dartpad_guide}

{@example /example/lib/floating_action_button/floating_action_button.1.dart#body}

</callout-box>

<callout-box>

此示例展示了带有额外颜色映射的 [FloatingActionButton]，具体说明参见：https://m3.material.io/components/floating-action-button/overview。

{@macro material_ui.dartpad_guide}

{@example /example/lib/floating_action_button/floating_action_button.2.dart#body}

</callout-box>

另请参阅：

- [Scaffold]，浮动操作按钮通常存在于其中。
- [ElevatedButton]，一种按下时其 Material 会升起阴影高度（elevation）的填充按钮。
- <https://material.io/design/components/buttons-floating-action-button.html>
- <https://m3.material.io/components/floating-action-button>

## 构造函数

### new

```dart
const FloatingActionButton({
  super.key,
  Widget? child,
  String? tooltip,
  Color? foregroundColor,
  Color? backgroundColor,
  Color? focusColor,
  Color? hoverColor,
  Color? splashColor,
  Object? heroTag = const _DefaultHeroTag(),
  double? elevation,
  double? focusElevation,
  double? hoverElevation,
  double? highlightElevation,
  double? disabledElevation,
  required VoidCallback? onPressed,
  MouseCursor? mouseCursor,
  bool mini = false,
  ShapeBorder? shape,
  Clip clipBehavior = Clip.none,
  FocusNode? focusNode,
  bool autofocus = false,
  MaterialTapTargetSize? materialTapTargetSize,
  bool isExtended = false,
  bool? enableFeedback,
})
```

创建一个圆形浮动操作按钮。

[elevation]、[highlightElevation] 和 [disabledElevation] 参数如果指定，则必须为非负数。

### extended

```dart
const FloatingActionButton.extended({
  super.key,
  String? tooltip,
  Color? foregroundColor,
  Color? backgroundColor,
  Color? focusColor,
  Color? hoverColor,
  Object? heroTag = const _DefaultHeroTag(),
  double? elevation,
  double? focusElevation,
  double? hoverElevation,
  Color? splashColor,
  double? highlightElevation,
  double? disabledElevation,
  required VoidCallback? onPressed,
  MouseCursor? mouseCursor,
  ShapeBorder? shape,
  bool isExtended = true,
  MaterialTapTargetSize? materialTapTargetSize,
  Clip clipBehavior = Clip.none,
  FocusNode? focusNode,
  bool autofocus = false,
  double? extendedIconLabelSpacing,
  EdgeInsetsGeometry? extendedPadding,
  TextStyle? extendedTextStyle,
  Widget? icon,
  required Widget label,
  bool? enableFeedback,
})
```

创建一个更宽的、[StadiumBorder] 形状的浮动操作按钮，可选带有 [icon] 和 [label]。

[elevation]、[highlightElevation] 和 [disabledElevation] 参数如果指定，则必须为非负数。

另请参阅：

- <https://m3.material.io/components/extended-fab>

### large

```dart
const FloatingActionButton.large({
  super.key,
  Widget? child,
  String? tooltip,
  Color? foregroundColor,
  Color? backgroundColor,
  Color? focusColor,
  Color? hoverColor,
  Color? splashColor,
  Object? heroTag = const _DefaultHeroTag(),
  double? elevation,
  double? focusElevation,
  double? hoverElevation,
  double? highlightElevation,
  double? disabledElevation,
  required VoidCallback? onPressed,
  MouseCursor? mouseCursor,
  ShapeBorder? shape,
  Clip clipBehavior = Clip.none,
  FocusNode? focusNode,
  bool autofocus = false,
  MaterialTapTargetSize? materialTapTargetSize,
  bool? enableFeedback,
})
```

创建一个大号的圆形浮动操作按钮。

此构造函数会覆盖浮动操作按钮的默认尺寸约束。

[elevation]、[focusElevation]、[hoverElevation]、[highlightElevation] 和 [disabledElevation] 参数如果指定，则必须为非负数。

### small

```dart
const FloatingActionButton.small({
  super.key,
  Widget? child,
  String? tooltip,
  Color? foregroundColor,
  Color? backgroundColor,
  Color? focusColor,
  Color? hoverColor,
  Color? splashColor,
  Object? heroTag = const _DefaultHeroTag(),
  double? elevation,
  double? focusElevation,
  double? hoverElevation,
  double? highlightElevation,
  double? disabledElevation,
  required VoidCallback? onPressed,
  MouseCursor? mouseCursor,
  ShapeBorder? shape,
  Clip clipBehavior = Clip.none,
  FocusNode? focusNode,
  bool autofocus = false,
  MaterialTapTargetSize? materialTapTargetSize,
  bool? enableFeedback,
})
```

创建一个小号的圆形浮动操作按钮。

此构造函数会覆盖浮动操作按钮的默认尺寸约束。

[elevation]、[focusElevation]、[hoverElevation]、[highlightElevation] 和 [disabledElevation] 参数如果指定，则必须为非负数。

## 实例属性

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### backgroundColor

按钮的背景颜色。

如果此属性为空，则使用环境中的 [FloatingActionButtonThemeData.backgroundColor]。如果该属性也为空，则使用 [ThemeData.colorScheme] 的 [ColorScheme.primaryContainer] 颜色。如果 [ThemeData.useMaterial3] 设置为 false，则使用 [ThemeData.colorScheme] 的 [ColorScheme.secondary] 颜色。

### child

树中位于此组件下方的组件。

通常是一个 [Icon]。

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

默认为 [Clip.none]。

### disabledElevation

按钮被禁用（[onPressed] 为空）时，此按钮相对于父组件放置的 z 坐标，即阴影高度（elevation）。

它控制浮动操作按钮下方阴影的大小。

默认值与 [elevation] 相同。将其设置为 0 会使浮动操作按钮的表现类似于 [ElevatedButton]，但会失去标志性的"悬浮"效果。该值始终为非负数。

另请参阅：

- [elevation]，默认的阴影高度。
- [highlightElevation]，按钮被按下时的阴影高度。

### elevation

此按钮相对于其父组件放置的 z 坐标，即阴影高度。

它控制浮动操作按钮下方阴影的大小。

默认值为 6，是浮动操作按钮的适当阴影高度。该值始终为非负数。

另请参阅：

- [highlightElevation]，按钮被按下时的阴影高度。
- [disabledElevation]，按钮被禁用时的阴影高度。

### enableFeedback

检测到手势时是否应提供声音和/或触觉反馈。

例如，在启用反馈的情况下，Android 上的点击会产生咔嗒声，长按会产生短暂震动。

如果为空，则使用 [FloatingActionButtonThemeData.enableFeedback]。如果两者都为空，则默认值为 true。

另请参阅：

- [Feedback]，用于为特定操作提供平台特定的反馈。

### extendedIconLabelSpacing

扩展型 [FloatingActionButton] 的图标与标签之间的间距。

如果为空，则使用 [FloatingActionButtonThemeData.extendedIconLabelSpacing]。如果该值也为空，则默认为 8.0。

### extendedPadding

扩展型 [FloatingActionButton] 内容的内边距。

如果为空，则使用 [FloatingActionButtonThemeData.extendedPadding]。如果该值也为空，则在提供图标时默认为 `EdgeInsetsDirectional.only(start: 16.0, end: 20.0)`，未提供图标时默认为 `EdgeInsetsDirectional.only(start: 20.0, end: 20.0)`。

### extendedTextStyle

扩展型 [FloatingActionButton] 标签的文本样式。

如果为空，则使用 [FloatingActionButtonThemeData.extendedTextStyle]。如果该值也为空，则使用字母间距为 1.2 的 [TextTheme.labelLarge]。

### focusColor

按钮获得输入焦点时用于填充按钮的颜色。

在 Material 3 中，默认为不透明度 0.1 的 [ColorScheme.onPrimaryContainer]。在 Material 2 中，默认为当前主题的 [ThemeData.focusColor]。

### focusElevation

按钮获得输入焦点时，此按钮相对于其父组件放置的 z 坐标，即阴影高度。

它控制浮动操作按钮下方阴影的大小。

默认值为 8，是浮动操作按钮获得焦点时的适当阴影高度。该值始终为非负数。

另请参阅：

- [elevation]，默认的阴影高度。
- [highlightElevation]，按钮被按下时的阴影高度。
- [disabledElevation]，按钮被禁用时的阴影高度。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### foregroundColor

按钮内图标和文本的默认前景色。

如果此属性为空，则使用环境中的 [FloatingActionButtonThemeData.foregroundColor]。如果该属性也为空，则使用 [ThemeData.colorScheme] 的 [ColorScheme.onPrimaryContainer] 颜色。如果 [ThemeData.useMaterial3] 设置为 false，则使用 [ThemeData.colorScheme] 的 [ColorScheme.onSecondary] 颜色。

### heroTag

应用于按钮的 [Hero] 组件的标签。

默认为一个与其他浮动操作按钮相匹配的标签。

如果不希望浮动操作按钮拥有 Hero 标签，可将此项显式设置为空。

如果未显式设置此项，则每个路由（即每个屏幕）只能有一个 [FloatingActionButton]，否则会产生标签冲突（同一路由上的多个 Hero 不能使用相同的标签）。Material Design 规范建议每个屏幕仅使用一个浮动操作按钮。

### highlightElevation

用户正在触摸按钮时，此按钮相对于其父组件放置的 z 坐标，即阴影高度。

它控制浮动操作按钮下方阴影的大小。

默认值为 12，是浮动操作按钮被触摸时的适当阴影高度。该值始终为非负数。

另请参阅：

- [elevation]，默认的阴影高度。

### hoverColor

指针悬停在按钮上时用于填充按钮的颜色。

在 Material 2 中，默认为当前主题的 [ThemeData.hoverColor]。在 Material 3 中，默认为不透明度 0.08 的 [ColorScheme.onPrimaryContainer]。

### hoverElevation

按钮处于启用状态且有指针悬停在其上时，此按钮相对于其父组件放置的 z 坐标，即阴影高度。

它控制浮动操作按钮下方阴影的大小。

默认值为 8，是浮动操作按钮有指针悬停其上时的适当阴影高度。该值始终为非负数。

另请参阅：

- [elevation]，默认的阴影高度。
- [highlightElevation]，按钮被按下时的阴影高度。
- [disabledElevation]，按钮被禁用时的阴影高度。

### isExtended

如果这是一个"扩展型"浮动操作按钮，则为 true。

通常，"扩展型"按钮拥有 [StadiumBorder] 形状的 [shape]，并且是通过 [FloatingActionButton.extended] 构造函数创建的。

[Scaffold] 会以缩放和旋转过渡的方式为普通浮动操作按钮的出现添加动画。扩展型浮动操作按钮则以缩放和淡入的方式出现。

### materialTapTargetSize

配置点击目标的最小尺寸。

默认为 [ThemeData.materialTapTargetSize]。

另请参阅：

- [MaterialTapTargetSize]，描述了此项如何影响点击目标。

### mini

控制此按钮的尺寸。

默认情况下，浮动操作按钮为非迷你尺寸，高度和宽度均为 56.0 逻辑像素。迷你浮动操作按钮的高度和宽度为 40.0 逻辑像素，布局宽度和高度为 48.0 逻辑像素。（由于浮动操作按钮在其底层 [RawMaterialButton.materialTapTargetSize] 上设置了 [MaterialTapTargetSize.padded]，因此每侧会额外增加 4 像素的内边距。）

### mouseCursor

{@macro material_ui.RawMaterialButton.mouseCursor}

如果此属性为空，则使用 [FloatingActionButtonThemeData.mouseCursor]。如果该值也为空，则使用 [WidgetStateMouseCursor.adaptiveClickable]。

### onPressed

按钮被点击或以其他方式激活时调用的回调。

如果将此项设置为空，则按钮会被禁用。

### shape

按钮的 [Material] 的形状。

按钮的高亮效果和水波纹会被裁剪为此形状。如果按钮具有阴影高度，则其投影也由此形状定义。

### splashColor

此 [FloatingActionButton] 的 [InkWell] 的水波纹颜色。

如果为空，则使用 [FloatingActionButtonThemeData.splashColor]；如果该值也为空，则在 Material 2 中使用 [ThemeData.splashColor]，在 Material 3 中使用不透明度 0.1 的 [ColorScheme.onPrimaryContainer]。

### tooltip

描述按下该按钮后将发生的操作的文本。

用户长按按钮时会显示此文本，该文本同时也用于无障碍功能。
