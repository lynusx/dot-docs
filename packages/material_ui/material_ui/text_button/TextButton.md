---
title: TextButton
slug: TextButton-class
---

一个 Material Design 风格的"文本按钮（Text Button）"。

请在工具栏、对话框中，或与其他内容内联但通过内边距与之保持间隔（以使按钮的存在显而易见）的场景中使用文本按钮。文本按钮没有可见的边框，因此必须依靠其相对于其他内容的位置来传达语境。在对话框和卡片中，文本按钮应当群组显示在其中一个底角。应避免在文本按钮会与其他内容混淆的地方使用它，例如在列表中间。

文本按钮是显示在（阴影高度为零的）[Material] 组件上的一个标签（[child]）。标签中的 [Text] 和 [Icon] 组件使用 [style] 的 [ButtonStyle.foregroundColor] 显示。按钮通过使用 [style] 的 [ButtonStyle.backgroundColor] 填充来响应触摸操作。

文本按钮的默认样式由 [defaultStyleOf] 定义。此文本按钮的样式可以通过其 [style] 参数覆盖。子树中所有文本按钮的样式可以通过 [TextButtonTheme] 覆盖，应用中所有文本按钮的样式可以通过 [Theme] 的 [ThemeData.textButtonTheme] 属性覆盖。

静态方法 [styleFrom] 提供了一种便捷方式，可以基于简单的取值创建文本按钮的 [ButtonStyle]。

如果 [onPressed] 和 [onLongPress] 回调均为 null，此按钮将被禁用，不会响应触摸操作。

<callout-box>

此示例展示了配置 TextButton 的多种方式，从最简单的默认外观到完全不像 Material Design 风格的版本。

{@macro material_ui.dartpad_guide}

{@example /example/lib/text_button/text_button.0.dart#body}

</callout-box>

<callout-box>

此示例演示了如何使用 [statesController] 参数创建一个支持 [WidgetState.selected] 的按钮。

{@macro material_ui.dartpad_guide}

{@example /example/lib/text_button/text_button.1.dart#body}

</callout-box>

另请参阅：

- [ElevatedButton]，一种按下时其 Material 会升起阴影高度的填充按钮。
- [FilledButton]，一种按下时不会升起阴影高度的填充按钮。
- [FilledButton.tonal]，一种使用次要填充颜色的填充按钮变体。
- [OutlinedButton]，一种带有描边边框、没有填充颜色的按钮。
- <https://material.io/design/components/buttons.html>
- <https://m3.material.io/components/buttons>

## 构造函数

### new

```dart
const TextButton({
  super.key,
  required VoidCallback? onPressed,
  VoidCallback? onLongPress,
  ValueChanged<bool>? onHover,
  ValueChanged<bool>? onFocusChange,
  ButtonStyle? style,
  FocusNode? focusNode,
  bool autofocus = false,
  Clip? clipBehavior,
  MaterialStatesController? statesController,
  bool? isSemanticButton,
  required Widget? child,
})
```

创建一个 [TextButton]。

### icon

```dart
TextButton.icon({
  super.key,
  required VoidCallback? onPressed,
  VoidCallback? onLongPress,
  ValueChanged<bool>? onHover,
  ValueChanged<bool>? onFocusChange,
  ButtonStyle? style,
  FocusNode? focusNode,
  bool autofocus = false,
  Clip? clipBehavior = Clip.none,
  MaterialStatesController? statesController,
  Widget? icon,
  required Widget label,
  IconAlignment? iconAlignment,
})
```

根据一对分别作为按钮 [icon] 和 [label] 的组件创建一个文本按钮。

图标和标签排列在一行中，两端内边距各为 8 个逻辑像素，两者之间间隔 8 个像素。

如果 [icon] 为 null，此构造函数将创建一个不显示图标的 [TextButton]。

{@macro material_ui.ButtonStyle.iconAlignment}

## 静态方法

### styleFrom

```dart
ButtonStyle styleFrom({
  Color? foregroundColor,
  Color? backgroundColor,
  Color? disabledForegroundColor,
  Color? disabledBackgroundColor,
  Color? shadowColor,
  Color? surfaceTintColor,
  Color? iconColor,
  double? iconSize,
  IconAlignment? iconAlignment,
  Color? disabledIconColor,
  Color? overlayColor,
  double? elevation,
  TextStyle? textStyle,
  EdgeInsetsGeometry? padding,
  Size? minimumSize,
  Size? fixedSize,
  Size? maximumSize,
  BorderSide? side,
  OutlinedBorder? shape,
  MouseCursor? enabledMouseCursor,
  MouseCursor? disabledMouseCursor,
  VisualDensity? visualDensity,
  MaterialTapTargetSize? tapTargetSize,
  Duration? animationDuration,
  bool? enableFeedback,
  AlignmentGeometry? alignment,
  InteractiveInkFeatureFactory? splashFactory,
  ButtonLayerBuilder? backgroundBuilder,
  ButtonLayerBuilder? foregroundBuilder,
})
```

一个静态便捷方法，用于根据简单的取值构造文本按钮的 [ButtonStyle]。

[foregroundColor] 和 [disabledForegroundColor] 颜色用于创建 [WidgetStateProperty] 类型的 [ButtonStyle.foregroundColor]；如果未指定 [overlayColor]，还会据此派生出 [ButtonStyle.overlayColor]。

[backgroundColor] 和 [disabledBackgroundColor] 颜色用于创建 [WidgetStateProperty] 类型的 [ButtonStyle.backgroundColor]。

类似地，[enabledMouseCursor] 和 [disabledMouseCursor] 参数用于构造 [ButtonStyle.mouseCursor]。

[iconColor]、[disabledIconColor] 用于构造 [ButtonStyle.iconColor]，[iconSize] 用于构造 [ButtonStyle.iconSize]。

如果 [iconColor] 为 null，按钮图标将使用 [foregroundColor]。如果 [foregroundColor] 也为 null，按钮图标将使用默认图标颜色。

如果指定了 [overlayColor] 且其值为 [Colors.transparent]，那么按下/聚焦/悬停时的高亮效果实际上会被禁用。否则将创建一个不透明度与默认值相同的 [WidgetStateProperty]。

其他所有参数要么直接使用，要么用于创建一个在所有状态下取值相同的 [WidgetStateProperty]。

所有参数默认均为 null。因此该方法默认返回一个不覆盖任何内容的 [ButtonStyle]。

例如，若要覆盖 [TextButton] 的默认文本和图标颜色，以及其叠加层颜色（并对按下、聚焦、悬停状态应用所有标准的不透明度调整），可以这样写：

```dart
TextButton(
  style: TextButton.styleFrom(foregroundColor: Colors.green),
  child: const Text('Give Kate a mix tape'),
  onPressed: () {
    // ...
  },
),
```

## 实例方法

### defaultStyleOf

```dart
ButtonStyle defaultStyleOf(BuildContext context)
```

override
定义按钮的默认外观。

{@template material_ui.text_button.default_style_of}
按钮 [child] 中的 [Text] 和 [Icon] 组件使用 [ButtonStyle] 的前景色渲染。当按钮获得焦点、被悬停或按下时，按钮的 [InkWell] 会叠加样式的叠加层颜色。按钮的背景色即为其 [Material] 颜色，默认是透明的。

下面列出了 [ButtonStyle] 的所有默认值。

在此列表中，"Theme.foo" 是 `Theme.of(context).foo` 的简写。像 "onSurface(0.38)" 这样的配色方案取值是 `onSurface.withOpacity(0.38)` 的简写。取值类型为 [WidgetStateProperty] 且后面没有跟子列表的属性，在所有状态下取值相同；否则各状态的取值会分别列出，"others" 表示其余所有状态。

下文的"默认字体大小"指的是 [defaultStyleOf] 方法中指定的字体大小（若未指定则为 14.0），并经过 `MediaQuery.textScalerOf(context).scale` 方法缩放。为便于阅读，EdgeInsets 构造函数和 `EdgeInsetsGeometry.lerp` 的名称已被缩写。

[ButtonStyle.textStyle] 的颜色不会被使用，而是使用 [ButtonStyle.foregroundColor] 的颜色。
{@endtemplate}

## Material 2 默认值

- `textStyle` - Theme.textTheme.button
- `backgroundColor` - transparent
- `foregroundColor`
- disabled - Theme.colorScheme.onSurface(0.38)
- others - Theme.colorScheme.primary
- `overlayColor`
- hovered - Theme.colorScheme.primary(0.08)
- focused or pressed - Theme.colorScheme.primary(0.12)
- `shadowColor` - Theme.shadowColor
- `elevation` - 0
- `padding`
- `default font size <= 14` - (horizontal(12), vertical(8))
- `14 < default font size <= 28` - lerp(all(8), horizontal(8))
- `28 < default font size <= 36` - lerp(horizontal(8), horizontal(4))
- `36 < default font size` - horizontal(4)
- `minimumSize` - Size(64, 36)
- `fixedSize` - null
- `maximumSize` - Size.infinite
- `side` - null
- `shape` - RoundedRectangleBorder(borderRadius: BorderRadius.circular(4))
- `mouseCursor` - WidgetStateMouseCursor.adaptiveClickable
- `visualDensity` - theme.visualDensity
- `tapTargetSize` - theme.materialTapTargetSize
- `animationDuration` - kThemeChangeDuration
- `enableFeedback` - true
- `alignment` - Alignment.center
- `splashFactory` - InkRipple.splashFactory

[TextButton.icon] 工厂构造函数的默认内边距取值略有不同：

- `padding`
- `default font size <= 14` - all(8)
- `14 < default font size <= 28 `- lerp(all(8), horizontal(4))
- `28 < default font size` - horizontal(4)

定义按钮描边外观的 `side` 默认值为 null。这意味着描边由按钮形状的 [OutlinedBorder.side] 定义。通常 [OutlinedBorder] 的 side 默认值为 [BorderSide.none]，因此不会绘制描边。

## Material 3 默认值

如果 [ThemeData.useMaterial3] 设置为 true，将使用以下默认值：

{@template material_ui.text_button.material3_defaults}

- `textStyle` - Theme.textTheme.labelLarge
- `backgroundColor` - transparent
- `foregroundColor`
- disabled - Theme.colorScheme.onSurface(0.38)
- others - Theme.colorScheme.primary
- `overlayColor`
- hovered - Theme.colorScheme.primary(0.08)
- focused or pressed - Theme.colorScheme.primary(0.1)
- others - null
- `shadowColor` - Colors.transparent,
- `surfaceTintColor` - null
- `elevation` - 0
- `padding`
- `default font size <= 14` - lerp(horizontal(12), horizontal(4))
- `14 < default font size <= 28` - lerp(all(8), horizontal(8))
- `28 < default font size <= 36` - lerp(horizontal(8), horizontal(4))
- `36 < default font size` - horizontal(4)
- `minimumSize` - Size(64, 40)
- `fixedSize` - null
- `maximumSize` - Size.infinite
- `side` - null
- `shape` - StadiumBorder()
- `mouseCursor` - WidgetStateMouseCursor.adaptiveClickable
- `visualDensity` - theme.visualDensity
- `tapTargetSize` - theme.materialTapTargetSize
- `animationDuration` - kThemeChangeDuration
- `enableFeedback` - true
- `alignment` - Alignment.center
- `splashFactory` - Theme.splashFactory

对于 [TextButton.icon] 工厂构造函数，`padding` 末端（通常是右侧）的取值从 12 增加为 16。
{@endtemplate}

### themeStyleOf

```dart
ButtonStyle? themeStyleOf(BuildContext context)
```

override
返回最近的 [TextButtonTheme] 祖先的 [TextButtonThemeData.style]。
