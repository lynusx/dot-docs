---
title: IconButton
slug: IconButton-class
---

一个 Material Design 风格的图标按钮。

图标按钮是绘制在 [Material] 组件上的一幅图片,通过在触摸时填充颜色(墨水)来做出响应。

图标按钮常用于 [AppBar.actions] 字段,但也可用于许多其他场合。

如果 [onPressed] 回调为 null,该按钮将处于禁用状态,不会对触摸做出响应。

要求其祖先节点之一必须是 [Material] 组件。在 Material Design 3 中,由于此组件基于 [ButtonStyleButton] 的子类构建,该要求不再适用。

无论实际 [iconSize] 是多少,图标按钮的点击区域都会尽可能至少为 kMinInteractiveDimension 像素大小,以满足 Material Design 规范中关于[触摸目标尺寸](https://material.io/design/layout/spacing-methods.html#touch-targets)的要求。[alignment] 控制图标本身在点击区域内的定位方式。

<callout-box>

此示例展示了一个使用 Material 图标 "volume_up" 来增大音量的 [IconButton]。

![](https://flutter.github.io/assets-for-api-docs/assets/material/icon_button.png)

{@macro material_ui.dartpad_guide}

{@example /example/lib/icon_button/icon_button.0.dart#body}

</callout-box>

### 图标尺寸

使用 [Icon] 创建图标按钮时,不要通过图标的 [Icon.size] 参数覆盖图标尺寸,而应使用图标按钮的 [iconSize] 参数。例如,应这样写:

```dart
IconButton(
  iconSize: 72,
  icon: const Icon(Icons.favorite),
  onPressed: () {
    // ...
  },
),
```

应避免这样写:

```dart
IconButton(
  icon: const Icon(Icons.favorite, size: 72),
  onPressed: () {
    // ...
  },
),
```

如果这样写,按钮的尺寸会基于默认图标尺寸,而不是 72,这可能导致意外的布局和裁剪问题。

### 添加填充背景

图标按钮不支持指定背景颜色或其他背景装饰,因为通常图标只是显示在父组件背景之上。出现在 [AppBar.actions] 中的图标按钮就是一个例子。

使用 [Ink] 组件可以很容易地创建带填充背景的图标按钮。[Ink] 组件会在底层的 [Material] 上绘制装饰,同时叠加由后代组件贡献的水波纹与高亮效果([InkResponse])。

<callout-box>

在此示例中,图标按钮的背景颜色通过一个子组件为 [IconButton] 的 [Ink] 组件定义。该图标按钮的填充背景是浅蓝色的实心圆形,大小与按钮相同。

![](https://flutter.github.io/assets-for-api-docs/assets/material/icon_button_background.png)

{@macro material_ui.dartpad_guide}

{@example /example/lib/icon_button/icon_button.1.dart#body}

</callout-box>

Material Design 3 引入了新类型(标准型与包含型)的 [IconButton]。默认的 [IconButton] 是标准类型。要创建填充型图标按钮,使用 [IconButton.filled];要创建色调填充型图标按钮,使用 [IconButton.filledTonal];要创建轮廓型图标按钮,使用 [IconButton.outlined]。

Material Design 3 还将 [IconButton] 视为切换按钮。为了不破坏现有应用,可通过 [isSelected] 属性可选地控制切换功能。

如果 [isSelected] 为 null,按钮将表现为普通按钮。如果 [isSelected] 非 null,按钮将表现为切换按钮。如果 [isSelected] 为 true,将显示 [selectedIcon];如果为 false,将显示普通的 [icon]。

在 Material Design 3 中,[IconTheme] 和 [IconButtonTheme] 都用于覆盖 [IconButton] 的默认样式。如果两者同时存在,无论哪个离 [IconButton] 更近,[IconButtonTheme] 都会覆盖 [IconTheme]。[IconButton] 的每个属性按以下优先级顺序解析:组件属性、[IconButtonTheme] 属性、[IconTheme] 属性,以及内部默认属性值。

在 Material Design 3 中,[IconButton.visualDensity] 在所有平台上都默认为 [VisualDensity.standard];否则,如果 [IconButton.visualDensity] 设为 [VisualDensity.compact],按钮将呈现圆角矩形形状。用户可以通过 [IconButtonTheme]、[IconButton.style] 或 [IconButton.visualDensity] 对其进行自定义。

<callout-box>

此示例展示了如何创建标准型、填充型、色调填充型和轮廓型的 [IconButton] 组件,具体描述参见: https://m3.material.io/components/icon-buttons/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/icon_button/icon_button.2.dart#body}

</callout-box>

<callout-box>

此示例展示了如何为标准型、填充型、色调填充型和轮廓型创建带切换功能的 [IconButton] 组件,具体描述参见: https://m3.material.io/components/icon-buttons/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/icon_button/icon_button.3.dart#body}

</callout-box>

另请参阅:

- [Icons],Material 图标库。
- [BackButton],一种"返回"操作的图标按钮,会自适应当前平台的惯例。
- [CloseButton],一种用于关闭页面的图标按钮。
- [AppBar],用于在应用顶部显示工具栏。
- [TextButton]、[ElevatedButton]、[OutlinedButton],用于带文字标签及可选图标的按钮。
- [InkResponse] 和 [InkWell],用于水波纹效果本身。

## 构造函数

### new

```dart
const IconButton({
  super.key,
  double? iconSize,
  VisualDensity? visualDensity,
  EdgeInsetsGeometry? padding,
  AlignmentGeometry? alignment,
  double? splashRadius,
  Color? color,
  Color? focusColor,
  Color? hoverColor,
  Color? highlightColor,
  Color? splashColor,
  Color? disabledColor,
  required VoidCallback? onPressed,
  ValueChanged<bool>? onHover,
  VoidCallback? onLongPress,
  MouseCursor? mouseCursor,
  FocusNode? focusNode,
  bool autofocus = false,
  String? tooltip,
  bool? enableFeedback,
  BoxConstraints? constraints,
  ButtonStyle? style,
  bool? isSelected,
  Widget? selectedIcon,
  MaterialStatesController? statesController,
  required Widget icon,
})
```

创建一个图标按钮。

图标按钮常用于 [AppBar.actions] 字段,但也可用于许多其他场合。

要求其祖先节点之一必须是 [Material] 组件。如果 [ThemeData.useMaterial3] 设为 true,该要求不再适用。

必须指定 [icon] 参数,通常为 [Icon] 或 [ImageIcon]。

### filled

```dart
const IconButton.filled({
  super.key,
  double? iconSize,
  VisualDensity? visualDensity,
  EdgeInsetsGeometry? padding,
  AlignmentGeometry? alignment,
  double? splashRadius,
  Color? color,
  Color? focusColor,
  Color? hoverColor,
  Color? highlightColor,
  Color? splashColor,
  Color? disabledColor,
  required VoidCallback? onPressed,
  ValueChanged<bool>? onHover,
  VoidCallback? onLongPress,
  MouseCursor? mouseCursor,
  FocusNode? focusNode,
  bool autofocus = false,
  String? tooltip,
  bool? enableFeedback,
  BoxConstraints? constraints,
  ButtonStyle? style,
  bool? isSelected,
  Widget? selectedIcon,
  MaterialStatesController? statesController,
  required Widget icon,
})
```

创建 IconButton 的填充型变体。

填充型图标按钮具有更高的视觉冲击力,应用于强调程度较高的操作,例如关闭麦克风或摄像头。

### filledTonal

```dart
const IconButton.filledTonal({
  super.key,
  double? iconSize,
  VisualDensity? visualDensity,
  EdgeInsetsGeometry? padding,
  AlignmentGeometry? alignment,
  double? splashRadius,
  Color? color,
  Color? focusColor,
  Color? hoverColor,
  Color? highlightColor,
  Color? splashColor,
  Color? disabledColor,
  required VoidCallback? onPressed,
  ValueChanged<bool>? onHover,
  VoidCallback? onLongPress,
  MouseCursor? mouseCursor,
  FocusNode? focusNode,
  bool autofocus = false,
  String? tooltip,
  bool? enableFeedback,
  BoxConstraints? constraints,
  ButtonStyle? style,
  bool? isSelected,
  Widget? selectedIcon,
  MaterialStatesController? statesController,
  required Widget icon,
})
```

创建 IconButton 的色调填充型变体。

色调填充型图标按钮介于填充型和轮廓型图标按钮之间。适用于该按钮需要比轮廓型稍强的强调程度的场景,例如与强调程度较高的操作搭配的次要操作。

### outlined

```dart
const IconButton.outlined({
  super.key,
  double? iconSize,
  VisualDensity? visualDensity,
  EdgeInsetsGeometry? padding,
  AlignmentGeometry? alignment,
  double? splashRadius,
  Color? color,
  Color? focusColor,
  Color? hoverColor,
  Color? highlightColor,
  Color? splashColor,
  Color? disabledColor,
  required VoidCallback? onPressed,
  ValueChanged<bool>? onHover,
  VoidCallback? onLongPress,
  MouseCursor? mouseCursor,
  FocusNode? focusNode,
  bool autofocus = false,
  String? tooltip,
  bool? enableFeedback,
  BoxConstraints? constraints,
  ButtonStyle? style,
  bool? isSelected,
  Widget? selectedIcon,
  MaterialStatesController? statesController,
  required Widget icon,
})
```

创建 IconButton 的轮廓型变体。

轮廓型图标按钮属于中等强调程度的按钮。适用于图标按钮需要比标准图标按钮更强、但比填充型或色调填充型图标按钮更弱的强调程度的场景。

## 静态方法

### styleFrom

```dart
ButtonStyle styleFrom({
  Color? foregroundColor,
  Color? backgroundColor,
  Color? disabledForegroundColor,
  Color? disabledBackgroundColor,
  Color? focusColor,
  Color? hoverColor,
  Color? highlightColor,
  Color? shadowColor,
  Color? surfaceTintColor,
  Color? overlayColor,
  double? elevation,
  Size? minimumSize,
  Size? fixedSize,
  Size? maximumSize,
  double? iconSize,
  BorderSide? side,
  OutlinedBorder? shape,
  EdgeInsetsGeometry? padding,
  MouseCursor? enabledMouseCursor,
  MouseCursor? disabledMouseCursor,
  VisualDensity? visualDensity,
  MaterialTapTargetSize? tapTargetSize,
  Duration? animationDuration,
  bool? enableFeedback,
  AlignmentGeometry? alignment,
  InteractiveInkFeatureFactory? splashFactory,
})
```

一个静态便捷方法,根据简单的值构造图标按钮的 [ButtonStyle]。此方法仅用于 Material 3。

[foregroundColor] 颜色用于创建 [WidgetStateProperty] 类型的 [ButtonStyle.foregroundColor] 值。指定 [foregroundColor] 的值即可指定按钮图标的颜色。如果未指定 [overlayColor],[hoverColor]、[focusColor] 和 [highlightColor] 颜色用于表示悬停、聚焦和按下状态。

如果指定了 [overlayColor] 且其值为 [Colors.transparent],则按下/聚焦/悬停时的高亮效果将实际上被取消。否则,会创建一个与默认值不透明度相同的 [WidgetStateProperty]。

使用 [backgroundColor] 设置按钮的背景填充颜色。使用 [disabledForegroundColor] 和 [disabledBackgroundColor] 指定按钮禁用状态下的图标颜色和填充颜色。

类似地,[enabledMouseCursor] 和 [disabledMouseCursor] 参数用于构造 [ButtonStyle].mouseCursor。

其余所有参数要么被直接使用,要么用于为所有状态创建一个具有单一值的 [WidgetStateProperty]。

所有参数默认均为 null,因此默认情况下此方法返回一个不覆盖任何内容的 [ButtonStyle]。

例如,要覆盖 [IconButton] 的默认图标颜色及其叠加层颜色(同时保留按下、聚焦和悬停状态下的标准不透明度调整),可以这样写:

```dart
IconButton(
  icon: const Icon(Icons.pets),
  style: IconButton.styleFrom(foregroundColor: Colors.green),
  onPressed: () {
    // ...
  },
),
```

## 实例属性

### alignment

定义图标在 IconButton 内的定位方式。

此属性可以为 null。如果为 null,默认为 [Alignment.center]。

另请参阅:

- [Alignment],一个包含常用常量的类,通常用于指定 [AlignmentGeometry]。
- [AlignmentDirectional],类似于 [Alignment],用于相对文本方向指定对齐方式。

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### color

按钮内图标启用时使用的颜色。默认将此决定权交给 [icon] 组件本身。

当 [onPressed] 非 null 时,图标处于启用状态。

```dart
IconButton(
  color: Colors.blue,
  icon: const Icon(Icons.sunny_snowing),
  onPressed: () {
    // ...
  },
)
```

### constraints

按钮的可选尺寸约束。

未指定时,默认值为:

```dart
const BoxConstraints(
  minWidth: kMinInteractiveDimension,
  minHeight: kMinInteractiveDimension,
)
```

其中 [kMinInteractiveDimension] 为 48.0,并在此基础上应用视觉密度。

默认约束确保按钮的可访问性。指定此参数可以创建比最小尺寸更小的按钮,但不建议这样做。

视觉密度使用指定的 [visualDensity] 参数(如已指定),否则使用 `Theme.of(context).visualDensity`。

### disabledColor

按钮内图标禁用时使用的颜色。默认为当前 [Theme] 的 [ThemeData.disabledColor]。

当 [onPressed] 为 null 时,图标处于禁用状态。

### enableFeedback

检测到的手势是否应提供声音和/或触觉反馈。

例如,在 Android 上,启用反馈时,点击会产生咔哒声,长按会产生短暂振动。

另请参阅:

- [Feedback],用于为特定操作提供平台特定的反馈。

### focusColor

按钮获得输入焦点时使用的颜色。

如果 [ThemeData.useMaterial3] 设为 true,此 [focusColor] 会被映射为聚焦状态下的 [ButtonStyle.overlayColor],以叠加层的形式绘制在按钮之上。因此,建议使用带一定透明度的颜色。例如,可以按如下方式自定义 [focusColor]:

```dart
IconButton(
  focusColor: Colors.orange.withValues(alpha: 0.3),
  icon: const Icon(Icons.sunny),
  onPressed: () {
    // ...
  },
)
```

默认为环境主题的 [ThemeData.focusColor]。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### highlightColor

按钮处于按下状态时使用的次要颜色。高亮颜色以纯色形式叠加在按钮颜色(如有)之上。如果高亮颜色带有透明度,按钮颜色会透过显示出来。按住按钮时,高亮效果会迅速淡入。

如果 [ThemeData.useMaterial3] 设为 true,此 [highlightColor] 会被映射为按下状态下的 [ButtonStyle.overlayColor],以叠加层的形式绘制在按钮之上。因此,建议使用带一定透明度的颜色。例如,可以按如下方式自定义 [highlightColor]:

```dart
IconButton(
  highlightColor: Colors.orange.withValues(alpha: 0.3),
  icon: const Icon(Icons.question_mark),
  onPressed: () {
    // ...
  },
)
```

默认为主题的高亮颜色 [ThemeData.highlightColor]。

### hoverColor

指针悬停在按钮上时使用的颜色。

如果 [ThemeData.useMaterial3] 设为 true,此 [hoverColor] 会被映射为悬停状态下的 [ButtonStyle.overlayColor],以叠加层的形式绘制在按钮之上。因此,建议使用带一定透明度的颜色。例如,可以按如下方式自定义 [hoverColor]:

```dart
IconButton(
  hoverColor: Colors.orange.withValues(alpha: 0.3),
  icon: const Icon(Icons.ac_unit),
  onPressed: () {
    // ...
  },
)
```

默认为环境主题的 [ThemeData.hoverColor]。

### icon

按钮内要显示的图标。

图标的 [Icon.size] 和 [Icon.color] 会通过 [IconTheme] 根据*此*组件的 [iconSize] 和 [color] 属性自动配置,因此不应在图标组件中显式指定。

参见 [Icon]、[ImageIcon]。

### iconSize

按钮内图标的尺寸。

如果为 null,则使用 [IconThemeData.size]。如果该值也为 null,默认尺寸为 24.0。

此处指定的尺寸会通过 [IconTheme] 传递给 [icon] 属性中的组件。在此处而非例如 [Icon.size] 属性中设置尺寸,可以让 [IconButton] 根据 [Icon] 调整水波纹区域的大小。如果改为使用 [Icon.size] 设置 [Icon] 的尺寸,[IconButton] 将默认使用 24.0,[Icon] 本身很可能会被裁剪。

此属性仅在 [icon] 是或包含 [Icon] 组件时使用。如果使用了其他组件,例如 [Image],此属性将被忽略。

如果 [ThemeData.useMaterial3] 设为 true 且此项为 null,[IconButton] 的尺寸将默认为 24.0。此处指定的尺寸会传递给 [ButtonStyle.iconSize] 属性。

### isSelected

图标按钮的可选选中状态。

如果此属性为 null,按钮将表现为普通的按压按钮;否则,按钮将根据 [isSelected] 的值在显示 [icon] 和 [selectedIcon] 之间切换。如果为 true,将显示 [selectedIcon];如果为 false,将显示 [icon]。

此属性仅在 [ThemeData.useMaterial3] 为 true 时使用。

### mouseCursor

{@macro material_ui.RawMaterialButton.mouseCursor}

如果设为 null,当 [onPressed] 为 null 时默认使用 [SystemMouseCursors.basic],否则默认使用 [WidgetStateMouseCursor.adaptiveClickable]。

### onHover

按钮被悬停时调用的回调。

### onLongPress

按钮被长按时调用的回调。

如果 onPressed 设为 null,则不会调用 onLongPress 回调。

### onPressed

按钮被点击或以其他方式激活时调用的回调。

如果此项设为 null,该按钮将被禁用。

### padding

按钮图标周围的内边距。整个带内边距的图标区域都会响应输入手势。

如果 [ThemeData.useMaterial3] 设为 false,内边距会按正方形比例应用于按钮的水波纹/高亮形状。例如,如果按钮是圆形,四周均应用内边距即可使图标在水波纹/高亮圆形中居中。否则,应使用 [Padding] 组件包裹 [IconButton],以在所需方向上应用内边距。

此属性可以为 null。如果为 null,默认为四周各 8.0 的内边距。

### selectedIcon

当 [isSelected] 为 true 时,按钮内要显示的图标。此属性可以为 null。如果为 null,选中和未选中状态都会使用原始的 [icon]。

图标的 [Icon.size] 和 [Icon.color] 会通过 [IconTheme] 根据 [iconSize] 和 [color] 属性自动配置,因此不应在图标组件中显式配置。

此属性仅在 [ThemeData.useMaterial3] 为 true 时使用。

另请参阅:

- [Icon],用于基于字体字形(而非图像)的图标。
- [ImageIcon],用于显示来自 [AssetImage] 或其他 [ImageProvider] 的图标。

### splashColor

按钮处于按下状态时使用的主颜色。水波纹以圆形叠加层的形式呈现,显示在 [highlightColor] 叠加层之上。水波纹叠加层的中心点与用户触摸事件的命中点对齐。如果触摸持续足够长的时间,水波纹叠加层会扩展以填满整个按钮区域。如果水波纹颜色带有透明度,高亮层和按钮颜色会透过显示出来。

如果 [ThemeData.useMaterial3] 设为 true,此属性将不会被使用。请改用 [highlightColor] 来显示按钮处于按下状态时的叠加层颜色。

默认为主题的水波纹颜色 [ThemeData.splashColor]。

### splashRadius

水波纹半径。

如果 [ThemeData.useMaterial3] 设为 true,此属性将不会被使用。

如果为 null,则使用 [Material.defaultSplashRadius] 的默认水波纹半径。

### statesController

{@macro material_ui.inkwell.statesController}

### style

自定义此按钮的外观。

此样式中的非 null 属性会覆盖 [_IconButtonM3.themeStyleOf] 和 [_IconButtonM3.defaultStyleOf] 中对应的属性。解析为非 null 值的 [WidgetStateProperty] 同样会覆盖 [_IconButtonM3.themeStyleOf] 和 [_IconButtonM3.defaultStyleOf] 中对应的 [WidgetStateProperty]。

[style] 仅用于 Material 3 的 [IconButton]。如果 [ThemeData.useMaterial3] 设为 true,自定义图标按钮时优先使用 [style],[style] 中定义的任何参数都会覆盖 [IconButton] 中的同名参数。

例如,如果 [IconButton] 的 [visualDensity] 设为 [VisualDensity.standard],而 [style] 的 [visualDensity] 设为 [VisualDensity.compact],该图标按钮的布局将采用 [VisualDensity.compact]。

默认为 null。

### tooltip

描述按钮被按下后将执行操作的文本。

用户长按按钮时会显示此文本,同时也用于无障碍访问。

### visualDensity

定义图标按钮布局的紧凑程度。

{@macro material_ui.themedata.visualDensity}

此属性可以为 null。如果为 null,在 Material Design 3 中默认为 [VisualDensity.standard],以确保按钮在所有平台上都呈圆形。

另请参阅:

- [ThemeData.visualDensity],为 [Theme] 内所有组件指定 [visualDensity]。
