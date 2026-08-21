---
title: Radio
slug: Radio-class
---

一个 Material Design 风格的单选按钮。

此组件基于 [RawRadio] 构建了一套 Material UI。

用于在多个互斥值之间进行选择。当一组中的某个单选按钮被选中时,该组中的其他单选按钮将不再处于选中状态。这些值的类型为 `T`,即 [Radio] 类的类型参数。枚举通常用于此目的。

此组件通常有一个 [RadioGroup] 祖先节点,该祖先节点接收一个 [RadioGroup.groupValue],其下 [value] 与之匹配的 [Radio] 将被选中。

<callout-box>

以下示例展示了包裹在 ListTile 中的 Radio 组件,效果类似于使用 RadioListTile 组件所能得到的效果。

当前选中的角色会传入 `RadioGroup.groupValue`,该值由示例的 `State` 维护。在本例中,由于 `_character` 被初始化为 `SingingCharacter.lafayette`,第一个 [Radio] 起始时将处于选中状态。

如果按下第二个单选按钮,示例的状态会通过 `setState` 更新,将 `_character` 更新为 `SingingCharacter.jefferson`。这会导致这些按钮根据更新后的 `RadioGroup.groupValue` 重新构建,从而使第二个按钮变为选中状态。

要求其祖先节点之一必须是 [Material] 组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/radio/radio.0.dart#body}

</callout-box>

<callout-box>

以下示例展示了如何使用 [WidgetStateProperty] 覆盖 [Radio] 的默认主题。

在此示例中:

- 第一个 [Radio] 使用了自定义的 [fillColor],该颜色会根据单选按钮是否被选中而变化。
- 第二个 [Radio] 根据其选中状态应用不同的 [backgroundColor]。
- 第三个 [Radio] 自定义了 [side] 属性,以在选中或未选中时显示不同的边框颜色。

{@macro material_ui.dartpad_guide}

{@example /example/lib/radio/radio.1.dart#body}

</callout-box>

另请参阅:

- [RadioListTile],将此组件与 [ListTile] 结合,以便为单选按钮添加标签。
- [Slider],用于在一个范围内选择一个值。
- [Checkbox] 和 [Switch],用于开启或关闭某个特定值。
- <https://material.io/design/components/selection-controls.html#radio-buttons>

## 构造函数

### new

```dart
const Radio({
  super.key,
  required T value,
  T? groupValue,
  ValueChanged<T?>? onChanged,
  MouseCursor? mouseCursor,
  bool toggleable = false,
  Color? activeColor,
  WidgetStateProperty<Color?>? fillColor,
  Color? focusColor,
  Color? hoverColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  VisualDensity? visualDensity,
  FocusNode? focusNode,
  bool autofocus = false,
  bool? enabled,
  RadioGroupRegistry<T>? groupRegistry,
  WidgetStateProperty<Color?>? backgroundColor,
  BorderSide? side,
  WidgetStateProperty<double?>? innerRadius,
})
```

创建一个 Material Design 风格的单选按钮。

此组件通常有一个 [RadioGroup] 祖先节点,该祖先节点接收一个 [RadioGroup.groupValue],其下 [value] 与之匹配的 [Radio] 将被选中。

[value] 是必需的。

### adaptive

```dart
const Radio.adaptive({
  super.key,
  required T value,
  T? groupValue,
  ValueChanged<T?>? onChanged,
  MouseCursor? mouseCursor,
  bool toggleable = false,
  Color? activeColor,
  WidgetStateProperty<Color?>? fillColor,
  Color? focusColor,
  Color? hoverColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  VisualDensity? visualDensity,
  FocusNode? focusNode,
  bool autofocus = false,
  bool useCupertinoCheckmarkStyle = false,
  bool? enabled,
  RadioGroupRegistry<T>? groupRegistry,
  WidgetStateProperty<Color?>? backgroundColor,
  BorderSide? side,
  WidgetStateProperty<double?>? innerRadius,
})
```

根据目标平台是 iOS 还是 macOS,遵循 Material Design 的[跨平台指南](https://material.io/design/platform-guidance/cross-platform-adaptation.html)创建一个自适应的 [Radio]。

在 iOS 和 macOS 上,此构造函数会创建一个 [CupertinoRadio],其功能和呈现方式与 Material 复选框相匹配,是 iOS 上预期的图形样式。在其他平台上,此构造函数会创建一个 Material Design 风格的 [Radio]。

如果创建的是 [CupertinoRadio],以下参数将被忽略: [mouseCursor]、[fillColor]、[hoverColor]、[overlayColor]、[splashRadius]、[materialTapTargetSize]、[visualDensity]。

[useCupertinoCheckmarkStyle] 仅在创建 [CupertinoRadio] 时使用。

目标平台基于当前 [Theme] 确定: [ThemeData.platform]。

## 实例属性

### activeColor

此单选按钮被选中时使用的颜色。

默认为 [ColorScheme.secondary]。

如果 [fillColor] 在 [WidgetState.selected] 状态下返回非 null 的颜色,将改用该颜色。

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### backgroundColor

{@template material_ui.Radio.backgroundColor}
单选按钮在所有 [WidgetState] 下的背景颜色。

在以下状态下解析:

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。
  {@endtemplate}

如果为 null,则使用环境中的 [RadioThemeData.backgroundColor]。如果该值也为 null,默认值在所有状态下均为透明。

### enabled

{@macro cupertino_ui.Radio.enabled}

### fillColor

{@template material_ui.radio.fillColor}
单选按钮在所有 [WidgetState] 下的填充颜色。

在以下状态下解析:

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。

<callout-box>

此示例根据 [Radio] 当前的 [WidgetState] 解析 [fillColor],在处于 [WidgetState.disabled] 时提供不同的 [Color]。

```dart
Radio<int>(
  value: 1,
  fillColor: WidgetStateProperty.resolveWith<Color>((Set<WidgetState> states) {
    if (states.contains(WidgetState.disabled)) {
      return Colors.orange.withValues(alpha: .32);
    }
    return Colors.orange;
  })
)
```

</callout-box>
{@endtemplate}

如果为 null,则在选中状态下使用 [activeColor] 的值。如果该值也为 null,则使用 [RadioThemeData.fillColor] 的值。如果该值也为 null 且 [ThemeData.useMaterial3] 为 false,则禁用状态下使用 [ThemeData.disabledColor],选中状态下使用 [ColorScheme.secondary],默认状态下使用 [ThemeData.unselectedWidgetColor];如果 [ThemeData.useMaterial3] 为 true,则禁用状态下使用 [ColorScheme.onSurface],选中状态下使用 [ColorScheme.primary],默认状态下使用 [ColorScheme.onSurfaceVariant]。

### focusColor

单选按钮的 [Material] 获得输入焦点时使用的颜色。

如果 [overlayColor] 在 [WidgetState.focused] 状态下返回非 null 的颜色,将改用该颜色。

如果为 null,则在聚焦状态下使用 [RadioThemeData.overlayColor] 的值。如果该值也为 null,则使用 [ThemeData.focusColor] 的值。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### groupRegistry

{@macro flutter.widget.RawRadio.groupRegistry}

除非另行提供,否则将使用 [BuildContext] 查找祖先 [RadioGroupRegistry]。

### groupValue

{@macro cupertino_ui.Radio.groupValue}

### hoverColor

{@template material_ui.radio.hoverColor}
指针悬停在单选按钮的 [Material] 上时使用的颜色。

如果 [overlayColor] 在 [WidgetState.hovered] 状态下返回非 null 的颜色,将改用该颜色。
{@endtemplate}

如果为 null,则在悬停状态下使用 [RadioThemeData.overlayColor] 的值。如果该值也为 null,则使用 [ThemeData.hoverColor] 的值。

### innerRadius

{@template material_ui.Radio.innerRadius}
单选按钮内圆在所有 [WidgetState] 下的半径。

在以下状态下解析:

- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。
  {@endtemplate}

如果为 null,则使用环境中的 [RadioThemeData.innerRadius]。如果该值也为 null,默认值在所有状态下均为 `4.5`。

### materialTapTargetSize

{@template material_ui.radio.materialTapTargetSize}
配置点击目标的最小尺寸。
{@endtemplate}

如果为 null,则使用 [RadioThemeData.materialTapTargetSize] 的值。如果该值也为 null,则使用 [ThemeData.materialTapTargetSize] 的值。

另请参阅:

- [MaterialTapTargetSize],介绍此项如何影响点击目标。

### mouseCursor

{@macro flutter.widget.RawRadio.mouseCursor}

如果为 null,则使用 [RadioThemeData.mouseCursor] 的值。如果该值也为 null,则使用 [WidgetStateMouseCursor.adaptiveClickable]。

### onChanged

{@macro cupertino_ui.Radio.onChanged}

例如:

```dart
Radio<SingingCharacter>(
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

此用法已弃用,请改用 [RadioGroup] 处理值的变化。

### overlayColor

{@template material_ui.radio.overlayColor}
单选按钮 [Material] 的颜色。

在以下状态下解析:

- [WidgetState.pressed]。
- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
  {@endtemplate}

如果为 null,则在按下、聚焦和悬停状态下分别使用带 [kRadialReactionAlpha] 透明度的 [activeColor]、[focusColor] 和 [hoverColor]。如果该值也为 null,则使用 [RadioThemeData.overlayColor] 的值。如果该值也为 null,则在 Material 2 中,按下、聚焦和悬停状态下分别使用带 [kRadialReactionAlpha] 透明度的 [ColorScheme.secondary]、[ThemeData.focusColor] 和 [ThemeData.hoverColor]。在 Material 3 中,默认值为:

- 选中
- 按下 - Theme.colorScheme.onSurface(0.1)
- 悬停 - Theme.colorScheme.primary(0.08)
- 聚焦 - Theme.colorScheme.primary(0.1)
- 按下 - Theme.colorScheme.primary(0.1)
- 悬停 - Theme.colorScheme.onSurface(0.08)
- 聚焦 - Theme.colorScheme.onSurface(0.1)

### side

{@template material_ui.Radio.side}
单选按钮圆形边框在所有 [WidgetState] 下的边框样式。

此属性可以是 [BorderSide],也可以是 [WidgetStateBorderSide],以便利用组件状态解析机制。

在以下状态下解析:

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。
  {@endtemplate}

如果为 null,则使用环境中的 [RadioThemeData.side]。如果该值也为 null,默认值为使用填充颜色的边框。

### splashRadius

{@template material_ui.radio.splashRadius}
圆形 [Material] 水波纹响应的半径。
{@endtemplate}

如果为 null,则使用 [RadioThemeData.splashRadius] 的值。如果该值也为 null,则使用 [kRadialReactionRadius]。

### toggleable

{@macro flutter.widget.RawRadio.toggleable}

<callout-box>

此示例展示了如何通过设置 [toggleable] 属性来启用取消选中单选按钮的功能。

{@macro material_ui.dartpad_guide}

{@example /example/lib/radio/radio.toggleable.0.dart#body}

</callout-box>

### useCupertinoCheckmarkStyle

控制 iOS 风格的单选按钮是否使用勾选标记样式。

仅在 [Radio.adaptive] 构造函数下可用。如果设为 true,在 Apple 平台上,单选按钮将呈现为 iOS 风格的勾选标记。通过 [CupertinoRadio.useCheckmarkStyle] 控制 [CupertinoRadio]。

默认为 false。

### value

{@macro flutter.widget.RawRadio.value}

### visualDensity

{@template material_ui.radio.visualDensity}
定义单选按钮布局的紧凑程度。
{@endtemplate}

{@macro material_ui.themedata.visualDensity}

如果为 null,则使用 [RadioThemeData.visualDensity] 的值。如果该值也为 null,则使用 [ThemeData.visualDensity] 的值。

另请参阅:

- [ThemeData.visualDensity],为 [Theme] 内所有组件指定 [visualDensity]。
