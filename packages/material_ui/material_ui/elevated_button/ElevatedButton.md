---
title: ElevatedButton
slug: ElevatedButton-class
---

一个 Material Design 风格的"凸起按钮"（elevated button）。

在原本较为扁平的布局中（例如内容繁多的长列表，或宽敞的空间中），可以使用凸起按钮来增加层次感。避免在已经具有高度层级的内容（如对话框或卡片）上使用凸起按钮。

凸起按钮是显示在 [Material] 组件上的一个标签 [child]，按下按钮时其 [Material.elevation] 会增大。标签的 [Text] 和 [Icon] 组件使用 [style] 的 [ButtonStyle.foregroundColor] 显示，按钮的填充背景为 [ButtonStyle.backgroundColor]。

凸起按钮的默认样式由 [defaultStyleOf] 定义。可以通过 [style] 参数覆盖此凸起按钮的样式。可以通过 [ElevatedButtonTheme] 覆盖子树中所有凸起按钮的样式，也可以通过 [Theme] 的 [ThemeData.elevatedButtonTheme] 属性覆盖应用程序中所有凸起按钮的样式。

静态方法 [styleFrom] 是根据简单的值创建凸起按钮 [ButtonStyle] 的便捷方式。

如果 [onPressed] 和 [onLongPress] 回调均为 null，按钮将被禁用。

<callout-box>

此示例生成了一个已启用和一个已禁用的 ElevatedButton。

{@macro material_ui.dartpad_guide}

{@example /example/lib/elevated_button/elevated_button.0.dart#body}

</callout-box>

另请参阅：

- [FilledButton]，按下时不会凸起的填充按钮。
- [FilledButton.tonal]，使用次要填充颜色的填充按钮变体。
- [OutlinedButton]，带描边边框且无填充颜色的按钮。
- [TextButton]，无边框也无填充颜色的按钮。
- <https://material.io/design/components/buttons.html>
- <https://m3.material.io/components/buttons>

## 构造函数

### new

```dart
const ElevatedButton({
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

创建一个 ElevatedButton。

### icon

```dart
ElevatedButton.icon({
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

根据一对分别作为按钮的 [icon] 和 [label] 的组件，创建一个凸起按钮。

图标和标签排列成一行，起始端内边距为 12 个逻辑像素，结束端为 16 个逻辑像素，两者之间的间隙为 8 个像素。

如果 [icon] 为 null，此构造函数将创建一个不显示图标的 [ElevatedButton]。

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

一个静态便捷方法，根据简单的值构造一个凸起按钮 [ButtonStyle]。

[foregroundColor] 和 [disabledForegroundColor] 颜色用于创建 [WidgetStateProperty] 类型的 [ButtonStyle.foregroundColor]；如果未指定 [overlayColor]，还会据此派生出 [ButtonStyle.overlayColor]。

如果指定了 [overlayColor] 且其值为 [Colors.transparent]，则按下/聚焦/悬停时的高亮效果实际上会被取消。否则会创建一个 [WidgetStateProperty]，其不透明度与默认值相同。

[backgroundColor] 和 [disabledBackgroundColor] 颜色用于创建 [WidgetStateProperty] 类型的 [ButtonStyle.backgroundColor]。

同样，[enabledMouseCursor] 和 [disabledMouseCursor] 参数用于构造 [ButtonStyle.mouseCursor]。

[iconColor]、[disabledIconColor] 用于构造 [ButtonStyle.iconColor]，[iconSize] 用于构造 [ButtonStyle.iconSize]。

如果 [iconColor] 为 null，按钮图标将使用 [foregroundColor]。如果 [foregroundColor] 也为 null，按钮图标将使用默认图标颜色。

按钮的高度是相对于 [elevation] 参数定义的。禁用时的高度与该参数值相同，悬停或获得焦点时使用 [elevation] + 2，按下时使用 elevation + 6。

其余所有参数要么被直接使用，要么用于为所有状态创建一个具有单一值的 [WidgetStateProperty]。

所有参数默认值均为 null，因此默认情况下此方法返回一个不覆盖任何内容的 [ButtonStyle]。

例如，要覆盖 [ElevatedButton] 的默认文字和图标颜色，以及其叠加颜色（覆盖颜色会针对按下、获得焦点和悬停状态应用标准的不透明度调整），可以这样写：

```dart
ElevatedButton(
  style: ElevatedButton.styleFrom(foregroundColor: Colors.green),
  onPressed: () {
    // ...
  },
  child: const Text('Jump'),
),
```

要更改填充颜色：

```dart
ElevatedButton(
  style: ElevatedButton.styleFrom(backgroundColor: Colors.green),
  onPressed: () {
    // ...
  },
  child: const Text('Meow'),
),
```

## 实例方法

### defaultStyleOf

```dart
ButtonStyle defaultStyleOf(BuildContext context)
```

override
定义按钮的默认外观。

按钮 [child] 中的 [Text] 和 [Icon] 组件使用 [ButtonStyle] 的前景色渲染。按钮的 [InkWell] 会在按钮获得焦点、悬停或按下时叠加该样式的叠加颜色。按钮的背景颜色即为其 [Material] 颜色。

下面列出了 ButtonStyle 的所有默认值。此列表中"Theme.foo"是 `Theme.of(context).foo` 的简写。类似"onSurface(0.38)"这样的配色方案取值是 `onSurface.withOpacity(0.38)` 的简写。对于 [WidgetStateProperty] 类型的属性，如果后面没有跟子列表，表示该属性在所有状态下取值相同；否则会为每个状态分别指定取值，"其他状态（others）"表示除已列出状态外的所有其他状态。

{@template material_ui.elevated_button.default_font_size}
下文中的"默认字号"是指 [defaultStyleOf] 方法中指定的字号（如未指定则为 14.0），并按 `MediaQuery.textScalerOf(context).scale` 方法进行缩放。为方便阅读，EdgeInsets 构造函数和 `EdgeInsetsGeometry.lerp` 的名称已进行了缩写。
{@endtemplate}

不会使用 [ButtonStyle.textStyle] 的颜色，而是改用 [ButtonStyle.foregroundColor] 的颜色。

## Material 2 默认值

- `textStyle` - Theme.textTheme.button
- `backgroundColor`
- 禁用时 - Theme.colorScheme.onSurface(0.12)
- 其他状态 - Theme.colorScheme.primary
- `foregroundColor`
- 禁用时 - Theme.colorScheme.onSurface(0.38)
- 其他状态 - Theme.colorScheme.onPrimary
- `overlayColor`
- 悬停时 - Theme.colorScheme.onPrimary(0.08)
- 获得焦点或按下时 - Theme.colorScheme.onPrimary(0.12)
- `shadowColor` - Theme.shadowColor
- `elevation`
- 禁用时 - 0
- 默认 - 2
- 悬停或获得焦点时 - 4
- 按下时 - 8
- `padding`
- `默认字号 <= 14` - horizontal(16)
- `14 < 默认字号 <= 28` - lerp(horizontal(16), horizontal(8))
- `28 < 默认字号 <= 36` - lerp(horizontal(8), horizontal(4))
- `36 < 默认字号` - horizontal(4)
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

[ElevatedButton.icon] 工厂构造函数的默认内边距值略有不同：

- `padding`
- `默认字号 <= 14` - start(12) end(16)
- `14 < 默认字号 <= 28` - lerp(start(12) end(16), horizontal(8))
- `28 < 默认字号 <= 36` - lerp(horizontal(8), horizontal(4))
- `36 < 默认字号` - horizontal(4)

`side` 的默认值为 null，它定义了按钮描边的外观。这意味着描边由按钮形状的 [OutlinedBorder.side] 定义。通常 [OutlinedBorder] 的 side 默认值为 [BorderSide.none]，因此不会绘制描边。

## Material 3 默认值

如果 [ThemeData.useMaterial3] 设置为 true，将使用以下默认值：

- `textStyle` - Theme.textTheme.labelLarge
- `backgroundColor`
- 禁用时 - Theme.colorScheme.onSurface(0.12)
- 其他状态 - Theme.colorScheme.surfaceContainerLow
- `foregroundColor`
- 禁用时 - Theme.colorScheme.onSurface(0.38)
- 其他状态 - Theme.colorScheme.primary
- `overlayColor`
- 悬停时 - Theme.colorScheme.primary(0.08)
- 获得焦点或按下时 - Theme.colorScheme.primary(0.1)
- `shadowColor` - Theme.colorScheme.shadow
- `surfaceTintColor` - Colors.transparent
- `elevation`
- 禁用时 - 0
- 默认 - 1
- 悬停时 - 3
- 获得焦点或按下时 - 1
- `padding`
- `默认字号 <= 14` - horizontal(24)
- `14 < 默认字号 <= 28` - lerp(horizontal(24), horizontal(12))
- `28 < 默认字号 <= 36` - lerp(horizontal(12), horizontal(6))
- `36 < 默认字号` - horizontal(6)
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

对于 [ElevatedButton.icon] 工厂构造函数，[ButtonStyle.padding] 的起始端（通常为左侧）值从 24 减少为 16。

### themeStyleOf

```dart
ButtonStyle? themeStyleOf(BuildContext context)
```

override
返回最近的 [ElevatedButtonTheme] 祖先的 [ElevatedButtonThemeData.style]。
