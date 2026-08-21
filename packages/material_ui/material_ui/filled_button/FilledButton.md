---
title: FilledButton
slug: FilledButton-class
---

一个 Material Design 填充按钮。

填充按钮的视觉效果仅次于 [FloatingActionButton]，应用于完成某个流程的重要、最终操作，例如**保存**、**立即加入**或**确认**。

填充按钮是一个显示在 [Material] 组件上的标签 [child]。标签的 [Text] 和 [Icon] 组件使用 [style] 中的 [ButtonStyle.foregroundColor] 绘制，按钮的填充背景则使用 [ButtonStyle.backgroundColor]。

填充按钮的默认样式由 [defaultStyleOf] 定义。可以通过 [style] 参数覆盖此填充按钮的样式。可以通过 [FilledButtonTheme] 覆盖某个子树中所有填充按钮的样式，也可以通过 [Theme] 的 [ThemeData.filledButtonTheme] 属性覆盖整个应用中所有填充按钮的样式。

静态方法 [styleFrom] 提供了一种便捷的方式，可以根据简单的值创建填充按钮的 [ButtonStyle]。

如果 [onPressed] 和 [onLongPress] 回调均为空，按钮将被禁用。

要创建“色调填充（filled tonal）”按钮，请使用 [FilledButton.tonal]。

<callout-box>

此示例生成了启用和禁用状态下的填充按钮及色调填充按钮。

{@macro material_ui.dartpad_guide}

{@example /example/lib/filled_button/filled_button.0.dart#body}

</callout-box>

## 视觉密度的影响

按钮的外观会受到外层 [Theme] 或其 [style] 中 [VisualDensity] 的影响。视觉密度会调整 [ButtonStyle.padding] 和 [ButtonStyle.minimumSize]，以适应不同平台上不同的界面密度需求。有关视觉密度如何影响组件布局及各平台默认值的更多详情，请参阅 [VisualDensity]。

另请参阅：

- [ElevatedButton]，一种按下时其 Material 会提升高度的填充按钮。
- [OutlinedButton]，一种带有轮廓边框、无填充色的按钮。
- [TextButton]，一种既无轮廓也无填充色的按钮。
- <https://material.io/design/components/buttons.html>
- <https://m3.material.io/components/buttons>

## 构造函数

### new

```dart
const FilledButton({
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
  required Widget? child,
})
```

创建一个 FilledButton。

### icon

```dart
FilledButton.icon({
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

根据 [icon] 和 [label] 创建一个填充按钮。

图标和标签以一行排列，两端留有内边距，中间留有间隙。

如果 [icon] 为空，此构造函数将创建一个不显示图标的 [FilledButton]。

{@macro material_ui.ButtonStyle.iconAlignment}

### tonal

```dart
const FilledButton.tonal({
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
  required Widget? child,
})
```

创建 FilledButton 的色调（tonal）变体。

色调填充按钮是 [FilledButton] 和 [OutlinedButton] 之间的一种折中方案。它们适用于优先级较低、但比轮廓按钮需要更多强调度的场景，例如引导流程中的“下一步”按钮。

### tonalIcon

```dart
FilledButton.tonalIcon({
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

根据 [icon] 和 [label] 创建一个色调填充按钮。

[icon] 和 [label] 以一行排列，两端留有内边距，中间留有间隙。

如果 [icon] 为空，此构造函数将创建一个不显示图标的 [FilledButton]。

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

一个静态便捷方法，根据简单的值构造填充按钮的 [ButtonStyle]。

[foregroundColor] 和 [disabledForegroundColor] 颜色用于创建 [WidgetStateProperty] 类型的 [ButtonStyle.foregroundColor]；如果未指定 [overlayColor]，还会据此派生出 [ButtonStyle.overlayColor]。

如果指定了 [overlayColor] 且其值为 [Colors.transparent]，按下/聚焦/悬停时的高亮效果实际上会被取消。否则会创建一个 [WidgetStateProperty]，其不透明度与默认值相同。

类似地，[enabledMouseCursor] 和 [disabledMouseCursor] 参数用于构造 [ButtonStyle.mouseCursor]。

[iconColor]、[disabledIconColor] 用于构造 [ButtonStyle.iconColor]，[iconSize] 用于构造 [ButtonStyle.iconSize]。

如果 [iconColor] 为空，按钮图标将使用 [foregroundColor]。如果 [foregroundColor] 也为空，按钮图标将使用默认图标颜色。

按钮的高度值相对于 [elevation] 参数定义。禁用状态下的高度与该参数值相同；当按钮处于悬停或聚焦状态时使用 [elevation] + 2；当按钮被按下时使用 elevation + 6。

其余所有参数要么被直接使用，要么用于创建一个在所有状态下都取相同值的 [WidgetStateProperty]。

所有参数默认为空，因此默认情况下此方法返回的 [ButtonStyle] 不会覆盖任何内容。

例如，要覆盖 [FilledButton] 的默认文本和图标颜色，以及其叠加层颜色，同时保留按下、聚焦和悬停状态下所有标准的不透明度调整，可以这样写：

```dart
FilledButton(
  style: FilledButton.styleFrom(foregroundColor: Colors.green),
  onPressed: () {},
  child: const Text('Filled button'),
);
```

或者针对色调填充变体：

```dart
FilledButton.tonal(
  style: FilledButton.styleFrom(foregroundColor: Colors.green),
  onPressed: () {},
  child: const Text('Filled tonal button'),
);
```

## 实例方法

### defaultStyleOf

```dart
ButtonStyle defaultStyleOf(BuildContext context)
```

override
定义按钮的默认外观。

按钮 [child] 中的 [Text] 和 [Icon] 组件使用 [ButtonStyle] 的前景色渲染。当按钮获得焦点、被悬停或被按下时，按钮的 [InkWell] 会叠加样式中的叠加层颜色。按钮的背景色即为其 [Material] 颜色。

以下列出了 ButtonStyle 的所有默认值。在此列表中，“Theme.foo”是 `Theme.of(context).foo` 的简写。像 “onSurface(0.38)” 这样的配色方案取值是 `onSurface.withOpacity(0.38)` 的简写。对于没有子列表的 [WidgetStateProperty] 类型属性，表示其在所有状态下取值相同；否则会按每种状态分别列出取值，“others” 表示其余所有状态。

{@macro material_ui.elevated_button.default_font_size}

[ButtonStyle.textStyle] 的颜色不会被使用，而是使用 [ButtonStyle.foregroundColor] 颜色。

- `textStyle` - Theme.textTheme.labelLarge
- `backgroundColor`
- disabled - Theme.colorScheme.onSurface(0.12)
- others - Theme.colorScheme.secondaryContainer
- `foregroundColor`
- disabled - Theme.colorScheme.onSurface(0.38)
- others - Theme.colorScheme.onSecondaryContainer
- `overlayColor`
- hovered - Theme.colorScheme.onSecondaryContainer(0.08)
- focused or pressed - Theme.colorScheme.onSecondaryContainer(0.12)
- `shadowColor` - Theme.colorScheme.shadow
- `surfaceTintColor` - null
- `elevation`
- disabled - 0
- default - 0
- hovered - 1
- focused or pressed - 0
- `padding`
- `default font size <= 14` - horizontal(16)
- `14 < default font size <= 28` - lerp(horizontal(16), horizontal(8))
- `28 < default font size <= 36` - lerp(horizontal(8), horizontal(4))
- `36 < default font size` - horizontal(4)
- `minimumSize` - Size(64, 40)
- `fixedSize` - null
- `maximumSize` - Size.infinite
- `side` - null
- `shape` - StadiumBorder()
- `mouseCursor` - WidgetStateMouseCursor.adaptiveClickable
- `visualDensity` - Theme.visualDensity
- `tapTargetSize` - Theme.materialTapTargetSize
- `animationDuration` - kThemeChangeDuration
- `enableFeedback` - true
- `alignment` - Alignment.center
- `splashFactory` - Theme.splashFactory

[FilledButton.icon] 工厂构造函数的默认内边距值略有不同：

- `padding`
- `default font size <= 14` - start(12) end(16)
- `14 < default font size <= 28` - lerp(start(12) end(16), horizontal(8))
- `28 < default font size <= 36` - lerp(horizontal(8), horizontal(4))
- `36 < default font size` - horizontal(4)

`side` 的默认值为空，用于定义按钮轮廓的外观。这意味着轮廓由按钮形状的 [OutlinedBorder.side] 定义。通常 [OutlinedBorder] 的 side 默认值为 [BorderSide.none]，因此不会绘制轮廓。

## Material 3 默认值

如果 [ThemeData.useMaterial3] 设置为 true，将使用以下默认值：

- `textStyle` - Theme.textTheme.labelLarge
- `backgroundColor`
- disabled - Theme.colorScheme.onSurface(0.12)
- others - Theme.colorScheme.secondaryContainer
- `foregroundColor`
- disabled - Theme.colorScheme.onSurface(0.38)
- others - Theme.colorScheme.onSecondaryContainer
- `overlayColor`
- hovered - Theme.colorScheme.onSecondaryContainer(0.08)
- focused or pressed - Theme.colorScheme.onSecondaryContainer(0.1)
- `shadowColor` - Theme.colorScheme.shadow
- `surfaceTintColor` - Colors.transparent
- `elevation`
- disabled - 0
- default - 1
- hovered - 3
- focused or pressed - 1
- `padding`
- `default font size <= 14` - horizontal(24)
- `14 < default font size <= 28` - lerp(horizontal(24), horizontal(12))
- `28 < default font size <= 36` - lerp(horizontal(12), horizontal(6))
- `36 < default font size` - horizontal(6)
- `minimumSize` - Size(64, 40)
- `fixedSize` - null
- `maximumSize` - Size.infinite
- `side` - null
- `shape` - StadiumBorder()
- `mouseCursor` - WidgetStateMouseCursor.adaptiveClickable
- `visualDensity` - Theme.visualDensity
- `tapTargetSize` - Theme.materialTapTargetSize
- `animationDuration` - kThemeChangeDuration
- `enableFeedback` - true
- `alignment` - Alignment.center
- `splashFactory` - Theme.splashFactory

对于 [FilledButton.icon] 工厂构造函数，[ButtonStyle.padding] 起始侧（通常是左侧）的值从 24 减少到 16。

### themeStyleOf

```dart
ButtonStyle? themeStyleOf(BuildContext context)
```

override
返回最近的 [FilledButtonTheme] 祖先的 [FilledButtonThemeData.style]。
