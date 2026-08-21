---
title: ExpansionTile
slug: ExpansionTile-class
---

一个带有展开箭头图标的单行 [ListTile]，点击该图标可展开或折叠此 tile，以显示或隐藏 [children]。

此组件通常与 [ListView] 搭配使用，以创建“展开/折叠”列表项。当与 [ListView] 等可滚动组件搭配使用时，必须为 [key] 指定一个唯一的 [PageStorageKey]，这样 [ExpansionTile] 在滚出和滚回可视区域时才能保存并恢复其展开状态。

此类会覆盖其 [ListTile] 的 [ListTileThemeData.iconColor] 和 [ListTileThemeData.textColor] 主题属性。当 tile 展开和折叠时，这些颜色会在对应的值之间进行动画过渡：[iconColor] 与 [collapsedIconColor] 之间，以及 [textColor] 与 [collapsedTextColor] 之间。

在从左到右的语言中，展开箭头图标默认显示在右侧（即末端）。可以通过 [controlAffinity] 更改这一设置，它对应到 [ExpansionTile] 的 [leading] 和 [trailing] 属性。

<callout-box>

此示例演示了如何自定义 [ExpansionTile] 图标的位置和外观。

{@macro material_ui.dartpad_guide}

{@example /example/lib/expansion_tile/expansion_tile.0.dart#body}

</callout-box>

<callout-box>

此示例演示了如何使用 [ExpansibleController] 以编程方式展开或折叠 [ExpansionTile]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/expansion_tile/expansion_tile.1.dart#body}

</callout-box>

## 无障碍功能

[ExpansionTile] 的无障碍行为具有平台自适应性，基于设备的实际平台，而非主题所设置的平台。这确保了即使应用主题被配置为模拟其他平台的外观，iOS 和 macOS 上的 VoiceOver 等辅助技术仍能收到正确的平台专属语义提示。

另请参阅：

- [ListTile]，当展开 tile 表示一个子列表时，可用于创建展开 tile 的 [children]。
- <https://material.io/components/lists#types> 中的 “Expand and collapse” 一节

## 构造函数

### new

```dart
const ExpansionTile({
  super.key,
  Widget? leading,
  required Widget title,
  Widget? subtitle,
  ValueChanged<bool>? onExpansionChanged,
  List<Widget> children = const <Widget>[],
  Widget? trailing,
  bool showTrailingIcon = true,
  bool initiallyExpanded = false,
  bool maintainState = false,
  EdgeInsetsGeometry? tilePadding,
  CrossAxisAlignment? expandedCrossAxisAlignment,
  AlignmentGeometry? expandedAlignment,
  EdgeInsetsGeometry? childrenPadding,
  Color? backgroundColor,
  Color? collapsedBackgroundColor,
  Color? textColor,
  Color? collapsedTextColor,
  Color? iconColor,
  Color? collapsedIconColor,
  ShapeBorder? shape,
  ShapeBorder? collapsedShape,
  Clip? clipBehavior,
  ListTileControlAffinity? controlAffinity,
  ExpansibleController? controller,
  bool? dense,
  Color? splashColor,
  VisualDensity? visualDensity,
  double? minTileHeight,
  bool? enableFeedback = true,
  bool enabled = true,
  AnimationStyle? expansionAnimationStyle,
  bool internalAddSemanticForOnTap = false,
  WidgetStatesController? statesController,
})
```

创建一个带有展开箭头图标的单行 [ListTile]，点击该图标可展开或折叠此 tile，以显示或隐藏 [children]。[initiallyExpanded] 属性不能为 null。

## 实例属性

### backgroundColor

展开时在子列表后方显示的颜色。

如果此属性为 null，则使用 [ExpansionTileThemeData.backgroundColor]；如果该值也为 null，则使用 Colors.transparent。

另请参阅：

- [ExpansionTileTheme.of]，返回最近的 [ExpansionTileTheme] 的 [ExpansionTileThemeData]。

### children

tile 展开时显示的组件。

通常是 [ListTile] 组件。

### childrenPadding

指定 [children] 的内边距。

如果此属性为 null，则使用 [ExpansionTileThemeData.childrenPadding]；如果该值也为 null，则 [childrenPadding] 的值为 [EdgeInsets.zero]。

另请参阅：

- [ExpansionTileTheme.of]，返回最近的 [ExpansionTileTheme] 的 [ExpansionTileThemeData]。

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

如果此属性不为 null，且提供了自定义的折叠或展开形状，则会使用 [clipBehavior] 的值来裁剪该展开 tile。

如果此属性为 null，则使用 [ExpansionTileThemeData.clipBehavior]；如果该值也为 null，则默认为 [Clip.antiAlias]。

另请参阅：

- [ExpansionTileTheme.of]，返回最近的 [ExpansionTileTheme] 的 [ExpansionTileThemeData]。

### collapsedBackgroundColor

如果不为 null，则定义子列表折叠时 tile 的背景色。

如果此属性为 null，则使用 [ExpansionTileThemeData.collapsedBackgroundColor]；如果该值也为 null，则使用 Colors.transparent。

另请参阅：

- [ExpansionTileTheme.of]，返回最近的 [ExpansionTileTheme] 的 [ExpansionTileThemeData]。

### collapsedIconColor

子列表折叠时，tile 展开箭头图标的颜色。

用于覆盖 [ListTileThemeData.iconColor]。

如果此属性为 null，则使用 [ExpansionTileThemeData.collapsedIconColor]；如果该值也为 null 且 [ThemeData.useMaterial3] 为 true，则使用 [ColorScheme.onSurface]；否则默认使用 [ThemeData.unselectedWidgetColor] 颜色。

另请参阅：

- [ExpansionTileTheme.of]，返回最近的 [ExpansionTileTheme] 的 [ExpansionTileThemeData]。

### collapsedShape

子列表折叠时 tile 的边框形状。

如果此属性为 null，则使用 [ExpansionTileThemeData.collapsedShape]；如果该值也为 null，则使用垂直边默认颜色为 [Colors.transparent] 的 [Border]

另请参阅：

- [ExpansionTileTheme.of]，返回最近的 [ExpansionTileTheme] 的 [ExpansionTileThemeData]。

### collapsedTextColor

子列表折叠时 tile 标题的颜色。

用于覆盖 [ListTileThemeData.textColor]。

如果此属性为 null，则使用 [ExpansionTileThemeData.collapsedTextColor]；如果该值也为 null 且 [ThemeData.useMaterial3] 为 true，则 [title] 和 [subtitle] 会使用 [TextTheme.bodyLarge] 的颜色；否则默认使用 [TextTheme.titleMedium] 的颜色。

另请参阅：

- [ExpansionTileTheme.of]，返回最近的 [ExpansionTileTheme] 的 [ExpansionTileThemeData]。

### controlAffinity

通常用于强制将展开箭头图标固定在 tile 的起始边或末端边。

默认情况下，[controlAffinity] 的值为 [ListTileControlAffinity.platform]，这意味着展开箭头图标会出现在 tile 的末端。

### controller

如果提供了该控制器，可用它来展开和折叠 tile。

如果需要通过 tile 内某个组件触发的回调来控制 tile 的状态，使用 [ExpansibleController.of] 可能比传入一个控制器更方便。

### dense

{@macro material_ui.ListTile.dense}

### enableFeedback

{@macro material_ui.ListTile.enableFeedback}

### enabled

此展开 tile 是否可交互。

如果为 false，内部的 [ListTile] 会被禁用，其外观会根据主题发生变化，并禁止用户交互。

即使处于禁用状态，仍然可以通过 [ExpansionTileController] 以编程方式切换展开状态。

### expandedAlignment

指定 [children] 的对齐方式，tile 展开时这些子组件会排列成一列。

展开的 tile 内部使用 [Column] 组件来排列 [children]，并使用 [Align] 组件对该列进行对齐。[expandedAlignment] 参数会直接传给 [Align]。

修改此属性会控制该列在展开 tile 中的对齐方式，而不是控制 [children] 组件在列中的对齐方式。若要对齐 [children] 中的每个子组件，请参阅 [expandedCrossAxisAlignment]。

该列的宽度等于 [children] 中最宽子组件的宽度。

如果此属性为 null，则使用 [ExpansionTileThemeData.expandedAlignment]；如果该值也为 null，则 [expandedAlignment] 的值为 [Alignment.center]。

另请参阅：

- [ExpansionTileTheme.of]，返回最近的 [ExpansionTileTheme] 的 [ExpansionTileThemeData]。

### expandedCrossAxisAlignment

指定 tile 展开时 [children] 中每个子组件的对齐方式。

展开的 tile 内部使用 [Column] 组件来排列 [children]，`crossAxisAlignment` 参数会直接传给该 [Column]。

修改此属性会控制每个子组件在其所在 [Column] 中的交叉轴对齐方式。承载 [children] 的 [Column] 宽度将与 [children] 中最宽的子组件相同。该 [Column] 的宽度可能与展开 tile 的宽度不相等。

若要沿展开 tile 对齐该 [Column]，请改用 [expandedAlignment] 属性。

当该值为 null 时，[expandedCrossAxisAlignment] 的值为 [CrossAxisAlignment.center]。

### expansionAnimationStyle

用于覆盖展开动画的曲线和时长。

如果提供了 [AnimationStyle.duration]，会用它覆盖展开动画的时长；如果为 null，则使用 [ExpansionTileThemeData.expansionAnimationStyle] 中的 [AnimationStyle.duration]；否则默认值为 200ms。

如果提供了 [AnimationStyle.curve]，会用它覆盖展开动画的曲线；如果为 null，则使用 [ExpansionTileThemeData.expansionAnimationStyle] 中的 [AnimationStyle.curve]；否则默认使用 [Curves.easeIn]。

如果提供了 [AnimationStyle.reverseCurve]，会用它覆盖折叠动画的曲线；如果为 null，则使用 [ExpansionTileThemeData.expansionAnimationStyle] 中的 [AnimationStyle.reverseCurve]；否则将使用与展开相同的曲线。

要禁用主题动画，可使用 [AnimationStyle.noAnimation]。

<callout-box>

此示例展示了如何使用 [AnimationStyle] 覆盖 [ExpansionTile] 展开动画的曲线和时长。

{@macro material_ui.dartpad_guide}

{@example /example/lib/expansion_tile/expansion_tile.2.dart#body}

</callout-box>

### iconColor

子列表展开时，tile 展开箭头图标的颜色。

用于覆盖 [ListTileThemeData.iconColor]。

如果此属性为 null，则使用 [ExpansionTileThemeData.iconColor]；如果该值也为 null，则使用 [ColorScheme.primary] 的值。

另请参阅：

- [ExpansionTileTheme.of]，返回最近的 [ExpansionTileTheme] 的 [ExpansionTileThemeData]。

### initiallyExpanded

指定列表 tile 初始状态为展开（true）还是折叠（false）。

此外，如果在此组件构建之前调用了 [ExpansibleController.expand]，也可以通过提供的 [controller] 使 tile 初始状态为展开。

默认值为 false。

### internalAddSemanticForOnTap

当提供了 onTap 时，是否在语义信息中添加 button:true。这是一个临时标志位，用于帮助改变 ListTile 的 onTap 语义行为。

### leading

标题前显示的组件。

通常是一个 [CircleAvatar] 组件。

根据 [controlAffinity] 的取值，[leading] 组件可能会替代旋转的展开箭头图标。

### maintainState

指定 tile 展开和折叠时是否保持子组件的状态。

为 true 时，tile 折叠期间子组件仍保留在组件树中；为 false（默认值）时，tile 折叠时子组件会从组件树中移除，展开时再重新创建。

### minTileHeight

{@macro material_ui.ListTile.minTileHeight}

### onExpansionChanged

tile 展开或折叠时调用。

tile 开始展开时，此函数以 true 作为参数被调用；tile 开始折叠时，此函数以 false 作为参数被调用。

与其提供此属性，不如考虑将该回调作为监听器添加到所提供的 [controller] 上。

### shape

子列表展开时 tile 的边框形状。

如果此属性为 null，则使用 [ExpansionTileThemeData.shape]；如果该值也为 null，则使用垂直边默认颜色为 [ThemeData.dividerColor] 的 [Border]

另请参阅：

- [ExpansionTileTheme.of]，返回最近的 [ExpansionTileTheme] 的 [ExpansionTileThemeData]。

### showTrailingIcon

指定当 [trailing] 为 null 时，[ExpansionTile] 是否应构建一个默认的末端图标。

### splashColor

点击 tile 时水波纹反馈的颜色。

此颜色会直接传给底层 [ListTile] 的 `splashColor` 属性，用于控制点击 tile 时的水波纹动画。[ListTile] 内部使用了 [InkWell]（负责实际的水波纹效果），因此所提供的颜色会应用于该水波纹。

如果为 null，水波纹颜色将默认使用当前主题的 `ThemeData.splashColor`。

另请参阅：

- [ListTile.splashColor]，设置 tile 的水波纹颜色。
- [InkWell.splashColor]，决定 Material 组件中水波纹效果的颜色。
- [ThemeData.splashColor]，提供一个回退颜色。

### statesController

在组件的 [WidgetState] 发生变化时发出通知的控制器。

这允许监听并控制 tile 头部的状态，例如 [WidgetState.hovered]、[WidgetState.focused]、[WidgetState.pressed] 和 [WidgetState.disabled]。

如果为 null，底层的 [ListTile] 会创建并管理自己的 [WidgetStatesController]。

### subtitle

显示在标题下方的附加内容。

通常是一个 [Text] 组件。

### textColor

子列表展开时 tile 标题的颜色。

用于覆盖 [ListTileThemeData.textColor]。

如果此属性为 null，则使用 [ExpansionTileThemeData.textColor]；如果该值也为 null 且 [ThemeData.useMaterial3] 为 true，则 [title] 和 [subtitle] 会使用 [TextTheme.bodyLarge] 的颜色；否则默认使用 [ColorScheme.primary] 颜色。

另请参阅：

- [ExpansionTileTheme.of]，返回最近的 [ExpansionTileTheme] 的 [ExpansionTileThemeData]。

### tilePadding

指定 [ListTile] 的内边距。

与 [ListTile.contentPadding] 类似，此属性定义了 [leading]、[title]、[subtitle] 和 [trailing] 组件的内边距，但不会影响展开后 [children] 组件的内边距。

如果此属性为 null，则使用 [ExpansionTileThemeData.tilePadding]；如果该值也为 null，则 tile 的内边距为 `EdgeInsets.symmetric(horizontal: 16.0)`。

另请参阅：

- [ExpansionTileTheme.of]，返回最近的 [ExpansionTileTheme] 的 [ExpansionTileThemeData]。

### title

列表项的主要内容。

通常是一个 [Text] 组件。

### trailing

标题后显示的组件。

根据 [controlAffinity] 的取值，[trailing] 组件可能会替代旋转的展开箭头图标。

### visualDensity

定义展开 tile 布局的紧凑程度。

{@macro material_ui.themedata.visualDensity}
