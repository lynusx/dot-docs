---
title: CheckboxListTile
slug: CheckboxListTile-class
---

一个带有 [Checkbox] 的 [ListTile]。换句话说，就是一个带标签的复选框。

整个列表项都是可交互的：点击列表项中的任意位置都会切换复选框的状态。

在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=RkSqPAn9szs)上了解更多关于 [CheckboxListTile] 的信息。

此组件的 [value]、[onChanged]、[activeColor] 和 [checkColor] 属性与 [Checkbox] 组件上同名的属性完全相同。

[title]、[subtitle]、[isThreeLine]、[dense] 和 [contentPadding] 属性与 [ListTile] 上同名的属性类似。

此组件的 [selected] 属性与 [ListTile.selected] 属性类似。当项被选中时，此列表项的 [activeColor] 用作文本颜色；如果 [activeColor] 为空，则使用主题的 [CheckboxThemeData.overlayColor]。

此组件不会协调 [selected] 状态和 [value] 状态；如果想让复选框被选中时列表项也表现为已选中状态，需要给两者传入相同的值。

在从左到右的语言环境中，复选框默认显示在右侧（即结束边缘）。可以使用 [controlAffinity] 更改这一位置。[secondary] 组件放置在相反的一侧。这分别对应 [ListTile] 的 [ListTile.leading] 和 [ListTile.trailing] 属性。

此组件需要在组件树中有一个 [Material] 祖先组件才能绘制自身，通常由应用的 [Scaffold] 提供。[tileColor] 和 [selectedTileColor] 不是由 [CheckboxListTile] 自身绘制的，而是由祖先 [Material] 组件绘制的。在这种情况下，可以用一个 [Material] 组件包裹 [CheckboxListTile]，例如：

<callout-box>

```dart
ColoredBox(
  color: Colors.green,
  child: Material(
    child: CheckboxListTile(
      tileColor: Colors.red,
      title: const Text('CheckboxListTile with red background'),
      value: true,
      onChanged:(bool? value) { },
    ),
  ),
)
```

</callout-box>

## 用 [Material] 包裹 [CheckboxListTile] 时的性能考量

单独用 [Material] 包裹大量 [CheckboxListTile] 的开销很大。请只在确实需要的 [CheckboxListTile] 上单独包裹，或尽可能让它们共用一个公共的 [Material] 祖先组件。

要将 [CheckboxListTile] 显示为禁用状态，请将 [onChanged] 回调传为 null。

<callout-box>

![CheckboxListTile sample](https://flutter.github.io/assets-for-api-docs/assets/material/checkbox_list_tile.png)

此组件显示一个复选框，勾选后会减慢所有动画的速度（包括复选框自身被勾选时的动画！）。

此示例还需要导入 `package:flutter/scheduler.dart`，以便引用 [timeDilation]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/checkbox_list_tile/checkbox_list_tile.0.dart#body}

</callout-box>

<callout-box>

此示例演示了在不同配置下，[CheckboxListTile] 如何相对于文本定位复选框组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/checkbox_list_tile/checkbox_list_tile.1.dart#body}

</callout-box>

## CheckboxListTile 中的语义

由于整个 CheckboxListTile 都是可交互的，它应该将自身表现为单一的可交互实体。

为此，CheckboxListTile 组件会用 [MergeSemantics] 组件包裹其子组件。[MergeSemantics] 会尝试将其后代 [Semantics] 节点合并为语义树中的单个节点。因此，如果 CheckboxListTile 的任何子组件需要拥有自己的 [Semantics] 节点，CheckboxListTile 将抛出错误。

例如，不能将 [RichText] 组件嵌套为 CheckboxListTile 的后代。[RichText] 内嵌了一个手势识别器，需要拥有自己的 [Semantics] 节点，这与 CheckboxListTile 希望将其所有后代的语义节点合并为一个节点的意图直接冲突。因此，对于类似的用例，可能需要创建一个自定义的单选列表项组件来处理。

<callout-box>

![Checkbox list tile semantics sample](https://flutter.github.io/assets-for-api-docs/assets/material/checkbox_list_tile_semantics.png)

下面是一个自定义带标签复选框组件的示例，名为 LinkedLabelCheckbox，它包含一个可交互的、能处理点击手势的 [RichText] 组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/checkbox_list_tile/custom_labeled_checkbox.0.dart#body}

</callout-box>

## CheckboxListTile 并非我想要的效果

如果 CheckboxListTile 对其元素的内边距和定位方式不完全符合你的需求，你可以将 [Checkbox] 与其他组件（例如 [Text]、[Padding] 和 [InkWell]）组合起来，创建自定义的带标签复选框组件。

<callout-box>

![Custom checkbox list tile sample](https://flutter.github.io/assets-for-api-docs/assets/material/checkbox_list_tile_custom.png)

下面是一个自定义 LabeledCheckbox 组件的示例，你也可以轻松制作自己的可配置组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/checkbox_list_tile/custom_labeled_checkbox.1.dart#body}

</callout-box>

另请参阅：

- [ListTileTheme]，可用于影响列表项（包括复选框列表项）的样式。
- [RadioListTile]，一个用于单选按钮的类似组件。
- [SwitchListTile]，一个用于开关的类似组件。
- [ListTile] 和 [Checkbox]，构成此组件的基础组件。

## 构造函数

### new

```dart
const CheckboxListTile({
  super.key,
  required bool? value,
  required ValueChanged<bool?>? onChanged,
  MouseCursor? mouseCursor,
  Color? activeColor,
  WidgetStateProperty<Color?>? fillColor,
  Color? checkColor,
  Color? hoverColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  VisualDensity? visualDensity,
  FocusNode? focusNode,
  WidgetStatesController? statesController,
  bool autofocus = false,
  ShapeBorder? shape,
  BorderSide? side,
  bool isError = false,
  bool? enabled,
  Color? tileColor,
  Widget? title,
  Widget? subtitle,
  bool? isThreeLine,
  bool? dense,
  Widget? secondary,
  bool selected = false,
  ListTileControlAffinity? controlAffinity,
  EdgeInsetsGeometry? contentPadding,
  bool tristate = false,
  OutlinedBorder? checkboxShape,
  Color? selectedTileColor,
  ValueChanged<bool>? onFocusChange,
  bool? enableFeedback,
  double? horizontalTitleGap,
  double? minVerticalPadding,
  double? minLeadingWidth,
  double? minTileHeight,
  String? checkboxSemanticLabel,
  double checkboxScaleFactor = 1.0,
  ListTileTitleAlignment? titleAlignment,
  bool internalAddSemanticForOnTap = false,
})
```

创建一个由列表项和复选框组合而成的组件。

复选框列表项本身不维护任何状态。相反，当复选框的状态发生变化时，此组件会调用 [onChanged] 回调。大多数使用复选框的组件会监听 [onChanged] 回调，并用新的 [value] 重新构建复选框列表项，以更新复选框的视觉外观。

以下参数是必需的：

- [value]，决定复选框是否被勾选。仅当 [tristate] 为 true 时，[value] 才可以为空。
- [onChanged]，在复选框的值应该发生变化时被调用。可以设置为空以禁用复选框。

### adaptive

```dart
const CheckboxListTile.adaptive({
  super.key,
  required bool? value,
  required ValueChanged<bool?>? onChanged,
  MouseCursor? mouseCursor,
  Color? activeColor,
  WidgetStateProperty<Color?>? fillColor,
  Color? checkColor,
  Color? hoverColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  VisualDensity? visualDensity,
  FocusNode? focusNode,
  WidgetStatesController? statesController,
  bool autofocus = false,
  ShapeBorder? shape,
  BorderSide? side,
  bool isError = false,
  bool? enabled,
  Color? tileColor,
  Widget? title,
  Widget? subtitle,
  bool? isThreeLine,
  bool? dense,
  Widget? secondary,
  bool selected = false,
  ListTileControlAffinity? controlAffinity,
  EdgeInsetsGeometry? contentPadding,
  bool tristate = false,
  OutlinedBorder? checkboxShape,
  Color? selectedTileColor,
  ValueChanged<bool>? onFocusChange,
  bool? enableFeedback,
  double? horizontalTitleGap,
  double? minVerticalPadding,
  double? minLeadingWidth,
  double? minTileHeight,
  String? checkboxSemanticLabel,
  double checkboxScaleFactor = 1.0,
  ListTileTitleAlignment? titleAlignment,
  bool internalAddSemanticForOnTap = false,
})
```

创建一个由列表项和平台自适应复选框组合而成的组件。

此复选框使用 [Checkbox.adaptive]，在 iOS 平台上显示 [CupertinoCheckbox]，在其他平台上显示 [Checkbox]。

其他所有属性均与 [CheckboxListTile] 相同。

## 实例属性

### activeColor

此复选框被勾选时使用的颜色。

默认使用当前 [Theme] 的 [ColorScheme.secondary]。

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### checkColor

此复选框被勾选时，对勾图标使用的颜色。

默认为 Color(0xFFFFFFFF)。

### checkboxScaleFactor

控制应用于 [CheckboxListTile] 内 [Checkbox] 的缩放系数。

默认为 1.0。

### checkboxSemanticLabel

{@macro material_ui.checkbox.semanticLabel}

### checkboxShape

{@macro material_ui.checkbox.shape}

如果此属性为空，则使用 [ThemeData.checkboxTheme] 的 [CheckboxThemeData.shape]。如果该值也为空，则形状将是圆角半径为 1.0 的 [RoundedRectangleBorder]。

### contentPadding

定义环绕列表项内容的内边距。

此值会环绕 [CheckboxListTile] 中的 [Checkbox]、[title]、[subtitle] 和 [secondary] 组件。

当此值为空时，[contentPadding] 为 `EdgeInsets.symmetric(horizontal: 16.0)`。

### controlAffinity

控制组件相对于文本放置的位置。

### dense

此列表项是否属于纵向紧凑列表的一部分。

如果此属性为空，则其值基于 [ListTileThemeData.dense]。

### enableFeedback

{@macro material_ui.ListTile.enableFeedback}

另请参阅：

- [Feedback]，用于为特定操作提供平台特定的反馈。

### enabled

CheckboxListTile 是否可交互。

如果为 false，此列表项将使用当前 [Theme] 中的禁用颜色进行样式设置，且 [ListTile.onTap] 回调将不起作用。

### fillColor

填充复选框的颜色。

在以下状态下会进行解析：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.disabled]。

如果为空，则在选中状态下使用 [activeColor] 的值。如果该值也为空，则使用 [CheckboxThemeData.fillColor] 的值。如果该值仍为空，则使用默认值。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### horizontalTitleGap

{@macro material_ui.ListTile.horizontalTitleGap}

### hoverColor

{@macro material_ui.checkbox.hoverColor}

### internalAddSemanticForOnTap

如果提供了 onTap，是否在语义中添加 button:true。这是一个临时标志，用于帮助改变 ListTile 中 onTap 的语义行为。

### isError

{@macro material_ui.checkbox.isError}

默认为 false。

### isThreeLine

此列表项是否用于显示三行文本。

如果为空，则使用环境中的 [ListTileThemeData.isThreeLine]。如果该值也为空，则默认值为 `false`。

### materialTapTargetSize

{@macro material_ui.checkbox.materialTapTargetSize}

默认为 [MaterialTapTargetSize.shrinkWrap]。

### minLeadingWidth

{@macro material_ui.ListTile.minLeadingWidth}

### minTileHeight

{@macro material_ui.ListTile.minTileHeight}

### minVerticalPadding

{@macro material_ui.ListTile.minVerticalPadding}

### mouseCursor

鼠标指针进入或悬停在此组件上时使用的光标样式。

如果 [mouseCursor] 是一个 [WidgetStateMouseCursor]，则会使用 [WidgetStateProperty.resolve] 针对以下 [WidgetState] 进行解析：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.disabled]。

如果为空，则使用 [CheckboxThemeData.mouseCursor] 的值。如果该值也为空，则使用 [WidgetStateMouseCursor.clickable]。

### onChanged

在复选框的值应该发生变化时被调用。

复选框会将新值传给回调，但并不会真正改变状态，直到父组件用新值重新构建复选框列表项。

如果为空，复选框将显示为禁用状态。

<callout-box>

传给 [onChanged] 的回调应使用 [State.setState] 方法更新父级 [StatefulWidget] 的状态，以便父组件重新构建；例如：

```dart
CheckboxListTile(
  value: _throwShotAway,
  onChanged: (bool? newValue) {
    setState(() {
      _throwShotAway = newValue;
    });
  },
  title: const Text('Throw away your shot'),
)
```

</callout-box>

### onFocusChange

{@macro cupertino_ui.inkwell.onFocusChange}

### overlayColor

复选框 [Material] 的颜色。

在以下状态下会进行解析：

- [WidgetState.pressed]。
- [WidgetState.selected]。
- [WidgetState.hovered]。

如果为空，则在按下和悬停状态下使用带 [kRadialReactionAlpha] 透明度的 [activeColor] 和 [hoverColor]。如果该值也为空，则使用 [CheckboxThemeData.overlayColor] 的值。如果该值仍为空，则在按下和悬停状态下使用默认值。

### secondary

显示在列表项中与复选框相对一侧的组件。

通常是一个 [Icon] 组件。

### selected

是否以 [activeColor] 渲染图标和文本。

系统不会自动协调 [selected] 状态和 [value] 状态。如果想让复选框被选中时列表项也表现为已选中状态，需要给两者传入相同的值。

通常此属性保持默认值 false。

### selectedTileColor

如果非空，则定义 [CheckboxListTile.selected] 为 true 时的背景颜色。

### shape

{@macro material_ui.ListTile.shape}

### side

{@macro material_ui.checkbox.side}

给定的值会直接传给 [Checkbox.side]。

如果此属性为空，则使用 [ThemeData.checkboxTheme] 的 [CheckboxThemeData.side]。如果该值也为空，则边框宽度为 2。

### splashRadius

{@macro material_ui.checkbox.splashRadius}

如果为空，则使用 [CheckboxThemeData.splashRadius] 的值。如果该值也为空，则使用 [kRadialReactionRadius]。

### statesController

控制底层 [ListTile] 的交互状态。

### subtitle

显示在标题下方的附加内容。

通常是一个 [Text] 组件。

### tileColor

{@macro material_ui.ListTile.tileColor}

### title

列表项的主要内容。

通常是一个 [Text] 组件。

### titleAlignment

定义 [ListTile.leading] 和 [ListTile.trailing] 相对于 [ListTile] 标题（[ListTile.title] 和 [ListTile.subtitle]）的纵向对齐方式。

如果此属性为空，则使用 [ListTileThemeData.titleAlignment]。如果该值也为空，则使用 [ListTileTitleAlignment.threeLine]。

另请参阅：

- [ListTileTheme.of]，返回最近的 [ListTileTheme] 的 [ListTileThemeData]。

### tristate

如果为 true，则复选框的 [value] 可以是 true、false 或 null。

当复选框的值为 null 时，会显示一个短横线。

当三态复选框（[tristate] 为 true）被点击时，如果当前值为 false，其 [onChanged] 回调将传入 true；如果当前值为 true，则传入 null；如果当前值为 null，则传入 false（即点击时按 false => true => null => false 循环）。

如果 tristate 为 false（默认值），则 [value] 不能为空。

### value

此复选框是否被勾选。

### visualDensity

定义列表项布局的紧凑程度。

{@macro material_ui.themedata.visualDensity}
</content>
