---
title: OutlinedButton
slug: OutlinedButton-class
---

一个 Material Design 风格的"描边按钮（Outlined Button）"；本质上是一个带有描边边框的 [TextButton]。

描边按钮是中等强调度的按钮。它们承载着重要的操作，但并非应用中的主要操作。

描边按钮是显示在（阴影高度（elevation）为零的）[Material] 组件上的一个标签（[child]）。标签中的 [Text] 和 [Icon] 组件使用 [style] 的 [ButtonStyle.foregroundColor] 显示，描边的粗细和颜色由 [ButtonStyle.side] 定义。按钮通过使用 [style] 的 [ButtonStyle.overlayColor] 填充来响应触摸操作。

描边按钮的默认样式由 [defaultStyleOf] 定义。此描边按钮的样式可以通过其 [style] 参数覆盖。子树中所有文本按钮的样式可以通过 [OutlinedButtonTheme] 覆盖，应用中所有描边按钮的样式可以通过 [Theme] 的 [ThemeData.outlinedButtonTheme] 属性覆盖。

与 [TextButton] 或 [ElevatedButton] 不同，描边按钮拥有一个默认的 [ButtonStyle.side]，用于定义描边的外观。由于默认的 `side` 非空，它会无条件覆盖形状本身的 [OutlinedBorder.side]。换言之，若要同时指定描边按钮的形状 _和_ 描边的外观，必须同时指定 [ButtonStyle.shape] 和 [ButtonStyle.side] 属性。

<callout-box>

以下是一个基础 [OutlinedButton] 的示例。

{@macro material_ui.dartpad_guide}

{@example /example/lib/outlined_button/outlined_button.0.dart#body}

</callout-box>

静态方法 [styleFrom] 提供了一种便捷方式，可以基于简单的取值创建描边按钮的 [ButtonStyle]。

另请参阅：

- [ElevatedButton]，一种按下时其 Material 会升起阴影高度的填充按钮。
- [FilledButton]，一种按下时不会升起阴影高度的填充按钮。
- [FilledButton.tonal]，一种使用次要填充颜色的填充按钮变体。
- [TextButton]，一种没有描边或填充颜色的按钮。
- <https://material.io/design/components/buttons.html>
- <https://m3.material.io/components/buttons>

## 构造函数

### new

```dart
const OutlinedButton({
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
  required Widget? child,
})
```

创建一个 OutlinedButton。

### icon

```dart
OutlinedButton.icon({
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
  Widget? icon,
  required Widget label,
  IconAlignment? iconAlignment,
})
```

根据一对分别作为按钮 [icon] 和 [label] 的组件创建一个描边按钮。

图标和标签排列在一行中，起始端内边距为 12 个逻辑像素，末端为 16 个逻辑像素，两者之间间隔 8 个像素。

如果 [icon] 为 null，此构造函数将创建一个不显示图标的描边按钮。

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

一个静态便捷方法，用于根据简单的取值构造描边按钮的 [ButtonStyle]。

[foregroundColor] 和 [disabledForegroundColor] 颜色用于创建 [WidgetStateProperty] 类型的 [ButtonStyle.foregroundColor]；如果未指定 [overlayColor]，还会据此派生出 [ButtonStyle.overlayColor]。

[backgroundColor] 和 [disabledBackgroundColor] 颜色用于创建 [WidgetStateProperty] 类型的 [ButtonStyle.backgroundColor]。

类似地，[enabledMouseCursor] 和 [disabledMouseCursor] 参数用于构造 [ButtonStyle.mouseCursor]。

[iconColor]、[disabledIconColor] 用于构造 [ButtonStyle.iconColor]，[iconSize] 用于构造 [ButtonStyle.iconSize]。

如果 [iconColor] 为 null，按钮图标将使用 [foregroundColor]。如果 [foregroundColor] 也为 null，按钮图标将使用默认图标颜色。

如果指定了 [overlayColor] 且其值为 [Colors.transparent]，那么按下/聚焦/悬停时的高亮效果实际上会被禁用。否则将创建一个不透明度与默认值相同的 [WidgetStateProperty]。

其他所有参数要么直接使用，要么用于创建一个在所有状态下取值相同的 [WidgetStateProperty]。

所有参数默认均为 null，因此该方法默认返回一个不覆盖任何内容的 [ButtonStyle]。

例如，若要覆盖 [OutlinedButton] 的默认形状和描边，可以这样写：

```dart
OutlinedButton(
  style: OutlinedButton.styleFrom(
     shape: const StadiumBorder(),
     side: const BorderSide(width: 2, color: Colors.green),
  ),
  child: const Text('Seasons of Love'),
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

除了定义描边的 [ButtonStyle.side] 和 [ButtonStyle.padding] 之外，返回的样式与 [TextButton] 相同。

按钮 [child] 中的 [Text] 和 [Icon] 组件使用 [ButtonStyle] 的前景色渲染。当按钮获得焦点、被悬停或按下时，按钮的 [InkWell] 会叠加样式的叠加层颜色。按钮的背景色即为其 [Material] 颜色，默认是透明的。

下面列出了 ButtonStyle 的所有默认值。在此列表中，"Theme.foo" 是 `Theme.of(context).foo` 的简写。像 "onSurface(0.38)" 这样的配色方案取值是 `onSurface.withOpacity(0.38)` 的简写。取值类型为 [WidgetStateProperty] 且后面没有跟子列表的属性，在所有状态下取值相同；否则各状态的取值会分别列出，"others" 表示其余所有状态。

[ButtonStyle.textStyle] 的颜色不会被使用，而是使用 [ButtonStyle.foregroundColor]。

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
- `default font size <= 14` - horizontal(16)
- `14 < default font size <= 28` - lerp(horizontal(16), horizontal(8))
- `28 < default font size <= 36` - lerp(horizontal(8), horizontal(4))
- `36 < default font size` - horizontal(4)
- `minimumSize` - Size(64, 36)
- `fixedSize` - null
- `maximumSize` - Size.infinite
- `side` - BorderSide(width: 1, color: Theme.colorScheme.onSurface(0.12))
- `shape` - RoundedRectangleBorder(borderRadius: BorderRadius.circular(4))
- `mouseCursor` - WidgetStateMouseCursor.adaptiveClickable
- `visualDensity` - theme.visualDensity
- `tapTargetSize` - theme.materialTapTargetSize
- `animationDuration` - kThemeChangeDuration
- `enableFeedback` - true
- `alignment` - Alignment.center
- `splashFactory` - InkRipple.splashFactory

## Material 3 默认值

如果 [ThemeData.useMaterial3] 设置为 true，将使用以下默认值：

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
- `default font size <= 14` - horizontal(24)
- `14 < default font size <= 28` - lerp(horizontal(24), horizontal(12))
- `28 < default font size <= 36` - lerp(horizontal(12), horizontal(6))
- `36 < default font size` - horizontal(6)
- `minimumSize` - Size(64, 40)
- `fixedSize` - null
- `maximumSize` - Size.infinite
- `side`
- disabled - BorderSide(color: Theme.colorScheme.onSurface(0.12))
- others - BorderSide(color: Theme.colorScheme.outline)
- `shape` - StadiumBorder()
- `mouseCursor` - WidgetStateMouseCursor.adaptiveClickable
- `visualDensity` - theme.visualDensity
- `tapTargetSize` - theme.materialTapTargetSize
- `animationDuration` - kThemeChangeDuration
- `enableFeedback` - true
- `alignment` - Alignment.center
- `splashFactory` - Theme.splashFactory

对于 [OutlinedButton.icon] 工厂构造函数，[ButtonStyle.padding] 起始端（通常是左侧）的取值从 24 减少为 16。
