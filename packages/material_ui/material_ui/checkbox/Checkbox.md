---
title: Checkbox
slug: Checkbox-class
---

一个 Material Design 复选框。

复选框本身不维护任何状态。当复选框的状态发生变化时，该组件会调用 [onChanged] 回调。使用复选框的大多数组件都会监听 [onChanged] 回调，并用新的 [value] 重建复选框以更新其视觉外观。

如果 [tristate] 为 true，复选框可以显示三种取值——true、false 和 null。当 [value] 为 null 时会显示一条短横线。默认情况下 [tristate] 为 false，此时复选框的 [value] 必须为 true 或 false。

该组件要求其祖先节点中必须包含一个 [Material] 组件。

<callout-box>

此示例展示了如何通过 [WidgetStateProperty] 覆盖 [Checkbox] 的默认主题。在此示例中，当 [Checkbox] 处于按下、悬停或获得焦点状态时，复选框颜色为 `Colors.blue`；否则为 `Colors.red`。

{@macro material_ui.dartpad_guide}

{@example /example/lib/checkbox/checkbox.0.dart#body}

</callout-box>

<callout-box>

此示例展示了复选框错误状态的外观。

{@macro material_ui.dartpad_guide}

{@example /example/lib/checkbox/checkbox.1.dart#body}

</callout-box>

另请参阅：

- [CheckboxListTile]，将此组件与 [ListTile] 结合，可为复选框添加标签。
- [Switch]，语义与 [Checkbox] 类似的组件。
- [Radio]，用于在一组明确的取值中进行选择。
- [Slider]，用于在某个范围内选择数值。
- <https://material.io/design/components/selection-controls.html#checkboxes>
- <https://material.io/design/components/lists.html#types>

## 构造函数

### new

```dart
const Checkbox({
  super.key,
  required bool? value,
  bool tristate = false,
  required ValueChanged<bool?>? onChanged,
  MouseCursor? mouseCursor,
  Color? activeColor,
  WidgetStateProperty<Color?>? fillColor,
  Color? checkColor,
  Color? focusColor,
  Color? hoverColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  VisualDensity? visualDensity,
  FocusNode? focusNode,
  bool autofocus = false,
  OutlinedBorder? shape,
  BorderSide? side,
  bool isError = false,
  String? semanticLabel,
})
```

创建一个 Material Design 复选框。

复选框本身不维护任何状态。当复选框的状态发生变化时，该组件会调用 [onChanged] 回调。使用复选框的大多数组件都会监听 [onChanged] 回调，并用新的 [value] 重建复选框以更新其视觉外观。

以下参数为必需参数：

- [value]，决定复选框是否被选中。只有当 [tristate] 为 true 时，[value] 才可以为 null。
- [onChanged]，在复选框的值需要改变时被调用。可以设为 null 以禁用该复选框。

### adaptive

```dart
const Checkbox.adaptive({
  super.key,
  required bool? value,
  bool tristate = false,
  required ValueChanged<bool?>? onChanged,
  MouseCursor? mouseCursor,
  Color? activeColor,
  WidgetStateProperty<Color?>? fillColor,
  Color? checkColor,
  Color? focusColor,
  Color? hoverColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  VisualDensity? visualDensity,
  FocusNode? focusNode,
  bool autofocus = false,
  OutlinedBorder? shape,
  BorderSide? side,
  bool isError = false,
  String? semanticLabel,
})
```

根据目标平台是否为 iOS 或 macOS，按照 Material Design 的[跨平台指南](https://material.io/design/platform-guidance/cross-platform-adaptation.html)创建一个自适应的 [Checkbox]。

在 iOS 和 macOS 上，此构造函数会创建一个 [CupertinoCheckbox]，其功能和外观与 Material 复选框一致，且符合 iOS 平台的预期效果。在其他平台上，则会创建一个 Material Design 的 [Checkbox]。

如果创建的是 [CupertinoCheckbox]，以下参数会被忽略：[fillColor]、[hoverColor]、[overlayColor]、[splashRadius]、[materialTapTargetSize]、[visualDensity]、[isError]。不过 [shape] 和 [side] 仍会影响 [CupertinoCheckbox]，如果需要保持原生一致性，应妥善处理这两个参数。

目标平台由当前的 [Theme] 决定：[ThemeData.platform]。

## 静态属性

### width

复选框组件的宽度。

## 实例属性

### activeColor

此复选框被选中时使用的颜色。

默认值为 [ColorScheme.secondary]。

如果 [fillColor] 在 [WidgetState.selected] 状态下返回非空颜色，则会优先使用该颜色，而不是此属性。

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### checkColor

{@template material_ui.checkbox.checkColor}
此复选框被选中时，勾选图标所使用的颜色。
{@endtemplate}

如果为 null，则使用 [CheckboxThemeData.checkColor] 的值；如果该值也为 null，则使用 Color(0xFFFFFFFF)。

### fillColor

{@template material_ui.checkbox.fillColor}
复选框在所有 [WidgetState] 下的填充颜色。

在以下状态下会进行解析：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。

<callout-box>

此示例根据 [Checkbox] 当前的 [WidgetState] 来解析 [fillColor]，在 [WidgetState.disabled] 状态下提供不同的 [Color]。

```dart
Checkbox(
  value: true,
  onChanged: (_){},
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

如果为 null，则在选中状态下使用 [activeColor] 的值；如果该值也为 null，则使用 [CheckboxThemeData.fillColor] 的值；如果该值也为 null，则在禁用状态下使用 [ThemeData.disabledColor]，在选中状态下使用 [ColorScheme.secondary]，在默认状态下使用 [ThemeData.unselectedWidgetColor]。

### focusColor

复选框的 [Material] 在获得输入焦点时使用的颜色。

如果 [overlayColor] 在 [WidgetState.focused] 状态下返回非空颜色，则会优先使用该颜色。

如果为 null，则在获得焦点状态下使用 [CheckboxThemeData.overlayColor] 的值；如果该值也为 null，则使用 [ThemeData.focusColor] 的值。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### hoverColor

{@template material_ui.checkbox.hoverColor}
指针悬停在复选框上时，复选框的 [Material] 所使用的颜色。

如果 [overlayColor] 在 [WidgetState.hovered] 状态下返回非空颜色，则会优先使用该颜色。
{@endtemplate}

如果为 null，则在悬停状态下使用 [CheckboxThemeData.overlayColor] 的值；如果该值也为 null，则使用 [ThemeData.hoverColor] 的值。

### isError

{@template material_ui.checkbox.isError}
如果为 true，此复选框会显示错误状态。

此时复选框会使用不同的默认容器颜色和勾选颜色。该属性仅在 [ThemeData.useMaterial3] 设为 true 时生效。
{@endtemplate}

默认值为 false。

### materialTapTargetSize

{@template material_ui.checkbox.materialTapTargetSize}
配置点击目标区域的最小尺寸。
{@endtemplate}

如果为 null，则使用 [CheckboxThemeData.materialTapTargetSize] 的值；如果该值也为 null，则使用 [ThemeData.materialTapTargetSize] 的值。

另请参阅：

- [MaterialTapTargetSize]，了解该属性对点击目标区域的影响。

### mouseCursor

{@template material_ui.checkbox.mouseCursor}
鼠标指针进入或悬停在该组件上时显示的光标样式。

如果 [mouseCursor] 是 [WidgetStateMouseCursor]，则会使用 [WidgetStateProperty.resolve] 对以下 [WidgetState] 进行解析：

- [WidgetState.selected]。
- [WidgetState.focused]。
- [WidgetState.disabled]。
  {@endtemplate}

当 [value] 为 null 且 [tristate] 为 true 时，会额外包含 [WidgetState.selected] 状态。

如果此属性为 null，则使用 [CheckboxThemeData.mouseCursor] 的值；如果该值也为 null，则使用 [WidgetStateMouseCursor.adaptiveClickable]。

### onChanged

在复选框的值需要改变时被调用。

复选框会将新值传递给该回调，但实际状态不会改变，直到父组件用新值重建复选框为止。

如果此回调为 null，复选框将显示为禁用状态，且不会响应输入手势。

点击复选框时，如果 [tristate] 为 false（默认值），[onChanged] 回调会接收到 `!value`；如果 [tristate] 为 true，该回调会按 false → true → null 的顺序循环取值。

传给 [onChanged] 的回调应使用 [State.setState] 方法更新父级 [StatefulWidget] 的状态，以便父组件重建，例如：

```dart
Checkbox(
  value: _throwShotAway,
  onChanged: (bool? newValue) {
    setState(() {
      _throwShotAway = newValue!;
    });
  },
)
```

### overlayColor

{@template material_ui.checkbox.overlayColor}
复选框的 [Material] 所使用的颜色。

在以下状态下会进行解析：

- [WidgetState.pressed]。
- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
  {@endtemplate}

如果为 null，则在按下、获得焦点和悬停状态下分别使用带 [kRadialReactionAlpha] 透明度的 [activeColor]、[focusColor] 和 [hoverColor]；如果该值也为 null，则使用 [CheckboxThemeData.overlayColor] 的值；如果该值也为 null，则在按下、获得焦点和悬停状态下分别使用带 [kRadialReactionAlpha] 透明度的 [ColorScheme.secondary]、[ThemeData.focusColor] 和 [ThemeData.hoverColor]。

### semanticLabel

{@template material_ui.checkbox.semanticLabel}
复选框的语义标签，供屏幕阅读器播报。

该标签会被辅助技术（如 TalkBack/VoiceOver）播报。

此标签不会在界面上显示。
{@endtemplate}

### shape

{@template material_ui.checkbox.shape}
复选框的 [Material] 的形状。
{@endtemplate}

如果此属性为 null，则使用环境中的 [CheckboxThemeData.shape]；如果该值也为 null，则使用 [RoundedRectangleBorder]，在 Material 2 下圆角半径为 1.0，在 Material 3 下为 2.0。

### side

{@template material_ui.checkbox.side}
复选框边框的颜色和宽度。

该属性可以是 [WidgetStateBorderSide]，从而根据复选框的状态指定不同的边框颜色和宽度。

在以下状态下会进行解析：

- [WidgetState.pressed]。
- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。
- [WidgetState.error]。

如果该属性不是 [WidgetStateBorderSide] 且不为 null，则只在复选框的值为 false 时才会渲染。这种不同的处理方式是为了保持向后兼容。
{@endtemplate}

如果此属性为 null，则使用环境中的 [CheckboxThemeData.side]；如果该值也为 null，则边框宽度为 2。

### splashRadius

{@template material_ui.checkbox.splashRadius}
圆形 [Material] 水波纹反馈的溅射半径。
{@endtemplate}

如果为 null，则使用 [CheckboxThemeData.splashRadius] 的值；如果该值也为 null，则使用 [kRadialReactionRadius]。

### tristate

如果为 true，此复选框的 [value] 可以是 true、false 或 null。

当值为 null 时，[Checkbox] 会显示一条短横线。

点击三态复选框（[tristate] 为 true）时，如果当前值为 false，[onChanged] 回调会接收到 true；如果当前值为 true，会接收到 null；如果当前值为 null，会接收到 false（即点击时按 false ⇒ true ⇒ null ⇒ false 的顺序循环）。

如果 tristate 为 false（默认值），则 [value] 不能为 null。

### value

此复选框是否被选中。

当 [tristate] 为 true 时，值为 null 对应混合状态。当 [tristate] 为 false 时，该值不能为 null。

### visualDensity

{@template material_ui.checkbox.visualDensity}
定义复选框布局的紧凑程度。
{@endtemplate}

{@macro material_ui.themedata.visualDensity}

如果为 null，则使用 [CheckboxThemeData.visualDensity] 的值；如果该值也为 null，且 [ThemeData.useMaterial3] 为 false，则使用 [ThemeData.visualDensity] 的值；否则默认值为 [VisualDensity.standard]。

另请参阅：

- [ThemeData.visualDensity]，为 [Theme] 内的所有组件指定 [visualDensity]。
