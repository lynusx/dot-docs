---
title: RadioListTile
slug: RadioListTile-class
---

一个带有 [Radio] 的 [ListTile]，换言之，一个带标签的单选按钮。

整个列表项都是可交互的：点击图块内任意位置都会选中该单选按钮。

此组件通常有一个 [RadioGroup] 祖先节点，该祖先节点接收一个 [RadioGroup.groupValue]，其下 [value] 与之匹配的 [RadioListTile] 会被选中。

[title]、[subtitle]、[isThreeLine] 和 [dense] 属性与 [ListTile] 上的同名属性作用相同。

此组件的 [selected] 属性与 [ListTile.selected] 属性类似。选中状态下的 [fillColor] 会用作选中项的文本颜色。如果为 null，则使用 [activeColor]。

此组件不会协调 [selected] 状态与 [checked] 状态；要让列表项在其单选按钮被选中时看起来处于选中状态，需要在 [value] 与 [RadioGroup.groupValue] 匹配时手动将 [selected] 设为 true。

在从左到右的语言中，单选按钮默认显示在左侧（即前缘）。可以通过 [controlAffinity] 更改此设置。[secondary] 组件会放置在相反的一侧，分别对应 [ListTile] 的 [ListTile.leading] 和 [ListTile.trailing] 属性。

此组件要求组件树中存在一个 [Material] 祖先节点用于绘制自身，通常由应用的 [Scaffold] 提供。[tileColor] 和 [selectedTileColor] 并非由 [RadioListTile] 自身绘制，而是由祖先 [Material] 组件绘制。在这种情况下，可以用一个 [Material] 组件包裹 [RadioListTile]，例如：

<callout-box>

```dart
const ColoredBox(
  color: Colors.green,
  child: Material(
    child: RadioListTile<Meridiem>(
      tileColor: Colors.red,
      title: Text('AM'),
      value: Meridiem.am,
    ),
  ),
)
```

</callout-box>

## 用 [Material] 包裹 [RadioListTile] 时的性能考量

单独用 [Material] 包裹大量 [RadioListTile] 的开销很大。请考虑仅包裹确实需要的那些 [RadioListTile]，或尽可能使用一个共同的 [Material] 祖先节点。

<callout-box>

![RadioListTile sample](https://flutter.github.io/assets-for-api-docs/assets/material/radio_list_tile.png)

此组件展示了一对控制 `_character` 字段的单选按钮。该字段的类型为 `SingingCharacter`，是一个枚举。

{@macro material_ui.dartpad_guide}

{@example /example/lib/radio_list_tile/radio_list_tile.0.dart#body}

</callout-box>

<callout-box>

此示例展示了 [RadioListTile] 在不同配置下如何相对文本定位单选组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/radio_list_tile/radio_list_tile.1.dart#body}

</callout-box>

## RadioListTile 中的语义

由于整个 RadioListTile 都是可交互的，它应当将自身表示为单一的可交互实体。

为此，RadioListTile 组件用一个 [MergeSemantics] 组件包裹其子组件。[MergeSemantics] 会尝试将其后代 [Semantics] 节点合并为语义树中的单个节点。因此，如果 RadioListTile 的任何子组件需要自己独立的 [Semantics] 节点，RadioListTile 就会抛出错误。

例如，不能将 [RichText] 组件作为 RadioListTile 的后代嵌套使用。[RichText] 内嵌了一个需要独立 [Semantics] 节点的手势识别器，这与 RadioListTile 希望将所有后代语义节点合并为一个节点的意图直接冲突。因此，在类似场景下可能需要创建一个自定义的单选图块组件。

<callout-box>

![Radio list tile semantics sample](https://flutter.github.io/assets-for-api-docs/assets/material/radio_list_tile_semantics.png)

下面是一个名为 LinkedLabelRadio 的自定义带标签单选组件示例，其中包含一个处理点击手势的可交互 [RichText] 组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/radio_list_tile/custom_labeled_radio.0.dart#body}

</callout-box>

## RadioListTile 并不完全符合我的需求

如果 RadioListTile 对其元素的内边距和定位方式不完全符合你的需求，可以将 [Radio] 与 [Text]、[Padding]、[InkWell] 等其他组件组合，创建自定义的带标签单选组件。

<callout-box>

![Custom radio list tile sample](https://flutter.github.io/assets-for-api-docs/assets/material/radio_list_tile_custom.png)

下面是一个自定义 LabeledRadio 组件的示例，你也可以很轻松地创建自己的可配置组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/radio_list_tile/custom_labeled_radio.1.dart#body}

</callout-box>

另请参阅：

- [ListTileTheme]，可用于影响列表项（包括单选列表项）的样式。
- [CheckboxListTile]，用于复选框的类似组件。
- [SwitchListTile]，用于开关的类似组件。
- [ListTile] 和 [Radio]，构成此组件的基础组件。

## 构造函数

### new

```dart
const RadioListTile({
  super.key,
  required T value,
  T? groupValue,
  ValueChanged<T?>? onChanged,
  MouseCursor? mouseCursor,
  bool toggleable = false,
  Color? activeColor,
  WidgetStateProperty<Color?>? fillColor,
  Color? hoverColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  Widget? title,
  Widget? subtitle,
  bool? isThreeLine,
  bool? dense,
  Widget? secondary,
  bool selected = false,
  ListTileControlAffinity? controlAffinity,
  bool autofocus = false,
  EdgeInsetsGeometry? contentPadding,
  ShapeBorder? shape,
  Color? tileColor,
  Color? selectedTileColor,
  VisualDensity? visualDensity,
  FocusNode? focusNode,
  WidgetStatesController? statesController,
  ValueChanged<bool>? onFocusChange,
  bool? enableFeedback,
  double? horizontalTitleGap,
  double? minVerticalPadding,
  double? minLeadingWidth,
  double? minTileHeight,
  double radioScaleFactor = 1.0,
  ListTileTitleAlignment? titleAlignment,
  bool? enabled,
  bool internalAddSemanticForOnTap = false,
  WidgetStateProperty<Color?>? radioBackgroundColor,
  BorderSide? radioSide,
  WidgetStateProperty<double?>? radioInnerRadius,
})
```

创建一个列表项与单选按钮的组合。

此组件通常有一个 [RadioGroup] 祖先节点，该祖先节点接收一个 [RadioGroup.groupValue]，其下 [value] 与之匹配的 [RadioListTile] 会被选中。

必须提供 [value]

### adaptive

```dart
const RadioListTile.adaptive({
  super.key,
  required T value,
  T? groupValue,
  ValueChanged<T?>? onChanged,
  MouseCursor? mouseCursor,
  bool toggleable = false,
  Color? activeColor,
  WidgetStateProperty<Color?>? fillColor,
  Color? hoverColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  Widget? title,
  Widget? subtitle,
  bool? isThreeLine,
  bool? dense,
  Widget? secondary,
  bool selected = false,
  ListTileControlAffinity? controlAffinity,
  bool autofocus = false,
  EdgeInsetsGeometry? contentPadding,
  ShapeBorder? shape,
  Color? tileColor,
  Color? selectedTileColor,
  VisualDensity? visualDensity,
  FocusNode? focusNode,
  WidgetStatesController? statesController,
  ValueChanged<bool>? onFocusChange,
  bool? enableFeedback,
  double? horizontalTitleGap,
  double? minVerticalPadding,
  double? minLeadingWidth,
  double? minTileHeight,
  double radioScaleFactor = 1.0,
  bool? enabled,
  bool useCupertinoCheckmarkStyle = false,
  ListTileTitleAlignment? titleAlignment,
  bool internalAddSemanticForOnTap = false,
  WidgetStateProperty<Color?>? radioBackgroundColor,
  BorderSide? radioSide,
  WidgetStateProperty<double?>? radioInnerRadius,
})
```

创建一个列表项与平台自适应单选按钮的组合。

该复选框使用 [Radio.adaptive]，在 iOS 平台上显示 [CupertinoRadio]，在其他平台上显示 [Radio]。

其余所有属性均与 [RadioListTile] 相同。

## 实例属性

### activeColor

此单选按钮被选中时使用的颜色。

默认为当前 [Theme] 的 [ColorScheme.secondary]。

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### checked

无设置器
此单选按钮是否已勾选。

要控制此值，请相应设置 [value] 和 [groupValue]。

### contentPadding

定义环绕图块内容周围的内边距。

用于给 [RadioListTile] 中的 [Radio]、[title]、[subtitle] 和 [secondary] 组件设置内边距。

如果为 null，则使用 `EdgeInsets.symmetric(horizontal: 16.0)`。

### controlAffinity

控件相对于文本放置的位置。

### dense

此列表项是否属于垂直紧凑型列表的一部分。

如果此属性为 null，则其值基于 [ListTileThemeData.dense]。

### enableFeedback

{@macro material_ui.ListTile.enableFeedback}

另请参阅：

- [Feedback]，用于为特定操作提供平台特定的反馈。

### enabled

此组件是否可交互。

如果未提供，此组件在以下任一条件成立时都可交互：

- 提供了 [onChanged]。
- 在此组件之上存在一个类型相同（类型 T）的 [RadioGroup]。

如果将其设为 true，则上述条件中至少有一个也必须成立，否则会抛出断言错误。

### fillColor

填充单选按钮的颜色。

在以下状态下解析：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.disabled]。

如果为 null，则在选中状态下使用 [activeColor] 的值。如果该值也为 null，则使用 [RadioThemeData.fillColor] 的值。如果该值仍为 null，则使用默认值。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### groupValue

这组单选按钮当前选中的值。

如果此单选按钮的 [value] 与 [groupValue] 匹配，则视为已选中。

如果在 [RadioGroup] 下构建此组件，请将此值保持未赋值或为 null。

### horizontalTitleGap

{@macro material_ui.ListTile.horizontalTitleGap}

### hoverColor

{@macro material_ui.radio.hoverColor}

### internalAddSemanticForOnTap

如果提供了 onTap，是否在语义中添加 button:true。这是一个临时标志，用于帮助改变 ListTile onTap 语义的行为。

### isThreeLine

此列表项是否用于显示三行文本。

如果为 null，则使用 [ListTileThemeData.isThreeLine] 的值。如果该值也为 null，则使用 [ThemeData.listTileTheme] 的值。如果仍为 null，则默认值为 `false`。

### materialTapTargetSize

{@macro material_ui.radio.materialTapTargetSize}

默认为 [MaterialTapTargetSize.shrinkWrap]。

### minLeadingWidth

{@macro material_ui.ListTile.minLeadingWidth}

### minTileHeight

{@macro material_ui.ListTile.minTileHeight}

### minVerticalPadding

{@macro material_ui.ListTile.minVerticalPadding}

### mouseCursor

鼠标指针进入或悬停在此组件上时使用的光标。

如果 [mouseCursor] 是 [WidgetStateMouseCursor]，则会使用 [WidgetStateProperty.resolve] 处理以下 [WidgetState]：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.disabled]。

如果为 null，则使用 [RadioThemeData.mouseCursor] 的值。如果该值也为 null，则使用 [WidgetStateMouseCursor.clickable]。

### onChanged

当用户选中此单选按钮时调用。

单选按钮会将 [value] 作为参数传给此回调。单选按钮在父组件用新的 [groupValue] 重建单选图块之前实际上不会改变状态。

如果为 null，单选按钮会显示为禁用状态。

如果此单选按钮已被选中，则不会调用所提供的回调。

传给 [onChanged] 的回调应使用 [State.setState] 方法更新父级 [StatefulWidget] 的状态，以便重建父组件；例如：

```dart
RadioListTile<SingingCharacter>(
  title: const Text('Lafayette'),
  value: SingingCharacter.lafayette,
  // ignore: deprecated_member_use
  groupValue: _character,
  // ignore: deprecated_member_use
  onChanged: (SingingCharacter? newValue) {
    setState(() {
      _character = newValue;
    });
  },
)
```

### onFocusChange

{@macro cupertino_ui.inkwell.onFocusChange}

### overlayColor

单选按钮 [Material] 的颜色。

在以下状态下解析：

- [WidgetState.pressed]。
- [WidgetState.selected]。
- [WidgetState.hovered]。

如果为 null，则在按下和悬停状态下使用带 [kRadialReactionAlpha] 透明度的 [activeColor] 与 [hoverColor]。如果该值也为 null，则使用 [SwitchThemeData.overlayColor] 的值。如果该值仍为 null，则在按下和悬停状态下使用默认值。

### radioBackgroundColor

单选按钮背景在所有 [WidgetState] 下的颜色。

在以下状态下解析：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.disabled]。

如果为 null，则在所有状态下均为透明。

### radioInnerRadius

单选按钮内圆在所有 [WidgetState] 下的半径。

在以下状态下解析：

- [WidgetState.hovered]。
- [WidgetState.disabled]。

如果为 null，则在所有状态下默认值为 `4.5`。

### radioScaleFactor

控制应用于 [RadioListTile] 内 [Radio] 的缩放系数。

默认值为 1.0。

### radioSide

单选按钮圆形边框在所有 [WidgetState] 下的边线。

此属性可以是 [BorderSide]，也可以是 [WidgetStateBorderSide] 以利用组件状态解析机制。

在以下状态下解析：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.disabled]。

如果为 null，则默认使用基于填充颜色的边框。

### secondary

显示在图块中与单选按钮相反一侧的组件。

通常是一个 [Icon] 组件。

### selected

是否以 [activeColor] 渲染图标和文本。

系统不会自动协调 [selected] 状态与 [checked] 状态。要让列表项在其单选按钮被选中时看起来处于选中状态，需要在 [value] 与 [RadioGroup.groupValue] 匹配时手动将 [selected] 设为 true。

通常此属性保持默认值 false。

### selectedTileColor

如果非 null，则定义当 [RadioListTile.selected] 为 true 时的背景颜色。

### shape

如果指定，[shape] 定义 [RadioListTile] 的 [InkWell] 边框的形状。

### splashRadius

{@macro material_ui.radio.splashRadius}

如果为 null，则使用 [RadioThemeData.splashRadius] 的值。如果该值也为 null，则使用 [kRadialReactionRadius]。

### statesController

控制底层 [ListTile] 的交互状态。

### subtitle

显示在标题下方的附加内容。

通常是一个 [Text] 组件。

### tileColor

如果指定，则定义当 [RadioListTile.selected] 为 false 时 `RadioListTile` 的背景颜色。

### title

列表项的主要内容。

通常是一个 [Text] 组件。

### titleAlignment

定义 [ListTile.leading] 和 [ListTile.trailing] 相对于 [ListTile] 标题（[ListTile.title] 和 [ListTile.subtitle]）的垂直对齐方式。

如果此属性为 null，则使用 [ListTileThemeData.titleAlignment]。如果该值也为 null，则使用 [ListTileTitleAlignment.threeLine]。

另请参阅：

- [ListTileTheme.of]，返回最近的 [ListTileTheme] 的 [ListTileThemeData]。

### toggleable

如果设为 true，则允许在此单选列表项被选中后再次选中它时，将其恢复为不确定状态。

要表示恢复为不确定状态，[onChanged] 会以 null 作为参数被调用。

如果为 true，则在 [RadioGroup.groupValue] 不等于 [value] 时选中会调用 [RadioGroup.onChanged] 并传入 [value]；在 [RadioGroup.groupValue] 等于 [value] 时再次选中，则会传入 null。

如果为 false，则仅在 [groupValue] 不等于 [value] 时选中会调用 [RadioGroup.onChanged] 并传入 [value]，此单选列表项只能通过选中组内的另一个单选按钮（即改变 [RadioGroup.groupValue] 的值）来取消选中。

默认值为 false。

<callout-box>

此示例展示了如何通过设置 [toggleable] 属性来启用取消选中单选按钮的功能。

{@macro material_ui.dartpad_guide}

{@example /example/lib/radio_list_tile/radio_list_tile.toggleable.0.dart#body}

</callout-box>

### useCupertinoCheckmarkStyle

是否为 [CupertinoRadio] 控件使用复选框样式。

仅可在 [RadioListTile.adaptive] 构造函数下使用。如果设为 true，在 Apple 平台上单选按钮会显示为 iOS 风格的对勾。通过 [CupertinoRadio.useCheckmarkStyle] 控制 [CupertinoRadio]。

默认值为 false。

### value

此单选按钮所代表的值。

### visualDensity

定义列表项布局的紧凑程度。

{@macro material_ui.themedata.visualDensity}
