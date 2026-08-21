---
title: SwitchListTile
slug: SwitchListTile-class
---

一个带有 [Switch] 的 [ListTile]。换言之，即一个带标签的开关。

要了解更多关于 [SwitchListTile] 的信息，请参阅 [Flutter YouTube 频道](https://www.youtube.com/watch?v=0igIjvtEWNU)。

整个列表条目都是可交互的：点按条目内任意位置都会切换该开关。点按并拖动 [Switch] 同样会触发 [onChanged] 回调。

要确保 [onChanged] 能正确触发，必须妥善管理传入 [value] 的状态。通常做法是在 [onChanged] 中调用 [State.setState] 来切换该状态值。

该组件的 [value]、[onChanged]、[activeThumbColor]、[activeThumbImage] 和 [inactiveThumbImage] 属性，与 [Switch] 组件上同名属性完全相同。

该组件的 [title]、[subtitle]、[isThreeLine] 和 [dense] 属性，与 [ListTile] 上的同名属性类似。

该组件的 [selected] 属性与 [ListTile.selected] 属性类似。该条目的 [activeThumbColor] 会用作被选中条目的文本颜色；如果 [activeThumbColor] 为 null，则使用主题的 [SwitchThemeData.overlayColor]。

该组件不会自动协调 [selected] 状态与 [value]；要让该列表条目在开关打开时显示为选中状态，需为两者传入相同的值。

在从左到右的语言环境下，该开关默认显示在右侧（即位于 [ListTile.trailing] 插槽中），可通过 [controlAffinity] 更改此设置。[secondary] 组件则放置在 [ListTile.leading] 插槽中。

该组件需要组件树中存在一个 [Material] 祖先组件才能在其上绘制自身，这通常由应用的 [Scaffold] 提供。[tileColor] 和 [selectedTileColor] 并非由 [SwitchListTile] 自身绘制，而是由 [Material] 祖先组件绘制。在这种情况下，可以在 [SwitchListTile] 外包裹一个 [Material] 组件，例如：

<callout-box>

```dart
ColoredBox(
  color: Colors.green,
  child: Material(
    child: SwitchListTile(
      tileColor: Colors.red,
      title: const Text('SwitchListTile with red background'),
      value: true,
      onChanged:(bool? value) { },
    ),
  ),
)
```

</callout-box>

## 用 [Material] 包裹 [SwitchListTile] 时的性能考量

为大量 [SwitchListTile] 逐一包裹 [Material] 的开销很大。请考虑只为确实需要的 [SwitchListTile] 包裹 [Material]，或尽可能使用一个共同的 [Material] 祖先组件。

要将 [SwitchListTile] 显示为禁用状态，可将 [onChanged] 回调传入 null。

<callout-box>

![SwitchListTile 示例](https://flutter.github.io/assets-for-api-docs/assets/material/switch_list_tile.png)

该组件展示了一个开关，切换时会改变名为 `_lights` 的 [bool] 成员字段的状态。

{@macro material_ui.dartpad_guide}

{@example /example/lib/switch_list_tile/switch_list_tile.0.dart#body}

</callout-box>

<callout-box>

此示例演示了在不同配置下，[SwitchListTile] 如何相对于文本定位该开关组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/switch_list_tile/switch_list_tile.1.dart#body}

</callout-box>

## SwitchListTile 中的语义化

由于整个 SwitchListTile 都是可交互的，它应该将自身表示为单一的可交互实体。

为此，SwitchListTile 组件会用一个 [MergeSemantics] 组件包裹其子组件。[MergeSemantics] 会尝试将其后代 [Semantics] 节点合并为语义树中的单个节点。因此，如果 SwitchListTile 的任何子组件需要自己独立的 [Semantics] 节点，都会抛出错误。

例如，不能将 [RichText] 组件作为 SwitchListTile 的后代嵌套使用。[RichText] 内嵌了一个手势识别器，需要自己独立的 [Semantics] 节点，这与 SwitchListTile 希望将其所有后代的语义节点合并为一个的目标直接冲突。因此，对于类似的使用场景，可能需要创建自定义的单选条目组件来实现。

<callout-box>

![Switch list tile 语义化示例](https://flutter.github.io/assets-for-api-docs/assets/material/switch_list_tile_semantics.png)

下面是一个名为 LinkedLabelRadio 的自定义带标签单选组件示例，它包含一个能够处理点按手势的可交互 [RichText] 组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/switch_list_tile/custom_labeled_switch.0.dart#body}

</callout-box>

## SwitchListTile 不完全符合我的需求

如果 SwitchListTile 内边距和元素定位的方式不完全符合你的需求，可以将 [Switch] 与其他组件（如 [Text]、[Padding] 和 [InkWell]）组合，创建自定义的带标签开关组件。

<callout-box>

![自定义 switch list tile 示例](https://flutter.github.io/assets-for-api-docs/assets/material/switch_list_tile_custom.png)

下面是一个自定义 LabeledSwitch 组件的示例，不过你也可以轻松制作自己的可配置组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/switch_list_tile/custom_labeled_switch.1.dart#body}

</callout-box>

另请参阅：

- [ListTileTheme]，可用于影响列表条目（包括 switch list tile）的样式。
- [CheckboxListTile]，用于复选框的类似组件。
- [RadioListTile]，用于单选按钮的类似组件。
- [ListTile] 和 [Switch]，构成该组件的两个基础组件。

## 构造函数

### new

```dart
const SwitchListTile({
  super.key,
  required bool value,
  required ValueChanged<bool>? onChanged,
  Color? activeColor,
  Color? activeThumbColor,
  Color? activeTrackColor,
  Color? inactiveThumbColor,
  Color? inactiveTrackColor,
  ImageProvider? activeThumbImage,
  ImageErrorListener? onActiveThumbImageError,
  ImageProvider? inactiveThumbImage,
  ImageErrorListener? onInactiveThumbImageError,
  WidgetStateProperty<Color?>? thumbColor,
  WidgetStateProperty<Color?>? trackColor,
  WidgetStateProperty<Color?>? trackOutlineColor,
  WidgetStateProperty<Icon?>? thumbIcon,
  MaterialTapTargetSize? materialTapTargetSize,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  MouseCursor? mouseCursor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  FocusNode? focusNode,
  WidgetStatesController? statesController,
  ValueChanged<bool>? onFocusChange,
  bool autofocus = false,
  Color? tileColor,
  Widget? title,
  Widget? subtitle,
  bool? isThreeLine,
  bool? dense,
  EdgeInsetsGeometry? contentPadding,
  Widget? secondary,
  bool selected = false,
  ListTileControlAffinity? controlAffinity,
  ShapeBorder? shape,
  Color? selectedTileColor,
  VisualDensity? visualDensity,
  bool? enableFeedback,
  double? horizontalTitleGap,
  double? minVerticalPadding,
  double? minLeadingWidth,
  double? minTileHeight,
  Color? hoverColor,
  bool internalAddSemanticForOnTap = false,
})
```

创建一个列表条目与开关的组合。

该开关条目自身不维护任何状态。当开关的状态发生变化时，组件会调用 [onChanged] 回调。使用开关的大多数组件会监听 [onChanged] 回调，并使用新的 [value] 重建该开关条目以更新开关的外观。

以下参数是必需的：

- [value] 决定该开关是打开还是关闭。
- [onChanged] 会在用户打开或关闭该开关时调用。

### adaptive

```dart
const SwitchListTile.adaptive({
  super.key,
  required bool value,
  required ValueChanged<bool>? onChanged,
  Color? activeColor,
  Color? activeThumbColor,
  Color? activeTrackColor,
  Color? inactiveThumbColor,
  Color? inactiveTrackColor,
  ImageProvider? activeThumbImage,
  ImageErrorListener? onActiveThumbImageError,
  ImageProvider? inactiveThumbImage,
  ImageErrorListener? onInactiveThumbImageError,
  WidgetStateProperty<Color?>? thumbColor,
  WidgetStateProperty<Color?>? trackColor,
  WidgetStateProperty<Color?>? trackOutlineColor,
  WidgetStateProperty<Icon?>? thumbIcon,
  MaterialTapTargetSize? materialTapTargetSize,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  MouseCursor? mouseCursor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  FocusNode? focusNode,
  WidgetStatesController? statesController,
  ValueChanged<bool>? onFocusChange,
  bool autofocus = false,
  bool? applyCupertinoTheme,
  Color? tileColor,
  Widget? title,
  Widget? subtitle,
  bool? isThreeLine,
  bool? dense,
  EdgeInsetsGeometry? contentPadding,
  Widget? secondary,
  bool selected = false,
  ListTileControlAffinity? controlAffinity,
  ShapeBorder? shape,
  Color? selectedTileColor,
  VisualDensity? visualDensity,
  bool? enableFeedback,
  double? horizontalTitleGap,
  double? minVerticalPadding,
  double? minLeadingWidth,
  double? minTileHeight,
  Color? hoverColor,
  bool internalAddSemanticForOnTap = false,
})
```

创建一个带有自适应 [Switch] 的 Material [ListTile]，遵循 Material Design 的[跨平台指南](https://material.io/design/platform-guidance/cross-platform-adaptation.html)。

该组件使用 [Switch.adaptive]，根据外围的 [ThemeData.platform] 改变开关组件的图形样式。在 iOS 和 macOS 上会使用 [CupertinoSwitch]；在其他平台上则会使用 Material Design 的 [Switch]。

如果创建的是 [CupertinoSwitch]，以下参数将被忽略：[activeTrackColor]、[inactiveThumbColor]、[inactiveTrackColor]、[activeThumbImage]、[inactiveThumbImage]。

## 实例属性

### activeColor

{@macro material_ui.switch.activeColor}

默认值为当前 [Theme] 的 [ColorScheme.secondary]。

### activeThumbColor

{@macro material_ui.switch.activeThumbColor}

默认值为当前 [Theme] 的 [ColorScheme.secondary]。

### activeThumbImage

{@macro cupertino_ui.switch.activeThumbImage}

### activeTrackColor

{@macro material_ui.switch.activeTrackColor}

默认值为不透明度设为 50% 的 [ColorScheme.secondary]。

如果使用 [SwitchListTile.adaptive] 创建，则此属性会被忽略。

### applyCupertinoTheme

{@macro cupertino_ui.CupertinoSwitch.applyTheme}

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### contentPadding

该条目的内部内边距。

用于为 [SwitchListTile] 的内容（其 [title]、[subtitle]、[secondary] 和 [Switch] 组件）设置内缩边距。

如果为 null，则使用 [ListTile] 的默认值 `EdgeInsets.symmetric(horizontal: 16.0)`。

### controlAffinity

定义控件和 [secondary] 相对于文本的位置。

[controlAffinity] 的默认值为 [ListTileControlAffinity.platform]。

### dense

该列表条目是否属于垂直紧凑列表的一部分。

如果此属性为 null，则其值基于 [ListTileThemeData.dense]。

### dragStartBehavior

{@macro cupertino_ui.CupertinoSwitch.dragStartBehavior}

### enableFeedback

{@macro material_ui.ListTile.enableFeedback}

另请参阅：

- [Feedback]，用于为特定操作提供特定于平台的反馈。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### horizontalTitleGap

{@macro material_ui.ListTile.horizontalTitleGap}

### hoverColor

指针悬停在该条目 [Material] 上时的颜色。

### inactiveThumbColor

{@macro material_ui.switch.inactiveThumbColor}

默认值为 Material Design 规范中所述的颜色。

如果使用 [SwitchListTile.adaptive] 创建，则此属性会被忽略。

### inactiveThumbImage

{@macro cupertino_ui.switch.inactiveThumbImage}

如果使用 [SwitchListTile.adaptive] 创建，则此属性会被忽略。

### inactiveTrackColor

{@macro material_ui.switch.inactiveTrackColor}

默认值为 Material Design 规范中所述的颜色。

如果使用 [SwitchListTile.adaptive] 创建，则此属性会被忽略。

### internalAddSemanticForOnTap

如果提供了 onTap，是否为语义添加 button:true。这是一个临时标志，用于帮助改变 ListTile 的 onTap 语义行为。

### isThreeLine

该列表条目是否用于显示三行文本。

如果为 null，则使用 [ListTileThemeData.isThreeLine] 的值。如果该值也为 null，则使用 [ThemeData.listTileTheme] 的值。如果仍为 null，则默认值为 `false`。

### materialTapTargetSize

{@macro material_ui.switch.materialTapTargetSize}

默认值为 [MaterialTapTargetSize.shrinkWrap]。

### minLeadingWidth

{@macro material_ui.ListTile.minLeadingWidth}

### minTileHeight

{@macro material_ui.ListTile.minTileHeight}

### minVerticalPadding

{@macro material_ui.ListTile.minVerticalPadding}

### mouseCursor

鼠标指针进入或悬停在该组件上时所显示的光标。

如果 [mouseCursor] 是 [WidgetStateMouseCursor]，则会针对以下 [WidgetState] 使用 [WidgetStateProperty.resolve]：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.disabled]。

如果为 null，则使用 [SwitchThemeData.mouseCursor] 的值。如果该值也为 null，则使用 [WidgetStateMouseCursor.clickable]。

### onActiveThumbImageError

{@macro cupertino_ui.switch.onActiveThumbImageError}

### onChanged

当用户打开或关闭该开关时调用。

该开关会将新的取值传递给回调，但在父组件用新取值重建该开关条目之前，其状态不会真正发生变化。

如果为 null，该开关将以禁用状态显示。

提供给 [onChanged] 的回调应使用 [State.setState] 方法更新父级 [StatefulWidget] 的状态，从而使父组件得以重建，例如：

<callout-box>

```dart
SwitchListTile(
  value: _isSelected,
  onChanged: (bool newValue) {
    setState(() {
      _isSelected = newValue;
    });
  },
  title: const Text('Selection'),
)
```

</callout-box>

### onFocusChange

{@macro cupertino_ui.inkwell.onFocusChange}

### onInactiveThumbImageError

{@macro cupertino_ui.switch.onInactiveThumbImageError}

### overlayColor

该开关所在 [Material] 的颜色。

会在以下状态下解析：

- [WidgetState.pressed]。
- [WidgetState.selected]。
- [WidgetState.hovered]。

如果为 null，则在按下和悬停状态下使用带有 alpha 值 [kRadialReactionAlpha] 的 [activeThumbColor] 以及 [hoverColor]。如果该值也为 null，则使用 [SwitchThemeData.overlayColor] 的值。如果该值仍为 null，则在按下和悬停状态下使用默认值。

### secondary

在该条目中与开关相对一侧显示的组件。

通常是一个 [Icon] 组件。

### selected

是否使用 [activeThumbColor] 渲染图标和文本。

系统不会自动协调 [selected] 状态与 [value] 状态。要让该列表条目在开关打开时显示为选中状态，需为两者传入相同的值。

通常，此属性保持默认值 false 即可。

### selectedTileColor

如果非空，定义 [SwitchListTile.selected] 为 true 时的背景色。

### shape

{@macro material_ui.ListTile.shape}

### splashRadius

{@macro material_ui.switch.splashRadius}

如果为 null，则使用 [SwitchThemeData.splashRadius] 的值。如果该值也为 null，则使用 [kRadialReactionRadius]。

### statesController

控制底层 [ListTile] 的交互状态。

### subtitle

显示在标题下方的附加内容。

通常是一个 [Text] 组件。

### thumbColor

该开关滑钮的颜色。

会在以下状态下解析：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.disabled]。

如果为 null，则在选中状态下使用 [activeThumbColor] 的值，在默认状态下使用 [inactiveThumbColor] 的值。如果该值也为 null，则使用 [SwitchThemeData.thumbColor] 的值。如果该值仍为 null，则使用默认值。

### thumbIcon

该开关滑钮上使用的图标

会在以下状态下解析：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.disabled]。

如果为 null，则使用 [SwitchThemeData.thumbIcon] 的值。如果该值也为 null，则该 [Switch] 的滑钮上不会有任何图标。

### tileColor

{@macro material_ui.ListTile.tileColor}

### title

该列表条目的主要内容。

通常是一个 [Text] 组件。

### trackColor

该开关轨道的颜色。

会在以下状态下解析：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.disabled]。

如果为 null，则在选中状态下使用 [activeTrackColor] 的值，在默认状态下使用 [inactiveTrackColor] 的值。如果该值也为 null，则使用 [SwitchThemeData.trackColor] 的值。如果该值仍为 null，则使用默认值。

### trackOutlineColor

{@macro material_ui.switch.trackOutlineColor}

当该 [SwitchListTile] 请求获得焦点时，实际获得焦点的是 [ListTile]，因此该开关聚焦状态下的轮廓颜色会被忽略。

在 Material 3 中，选中状态下轮廓颜色默认透明，未选中状态下默认使用 [ColorScheme.outline]。在 Material 2 中，[Switch] 轨道没有轮廓。

### value

该开关是否处于选中状态。

### visualDensity

定义该列表条目布局的紧凑程度。

{@macro material_ui.themedata.visualDensity}
