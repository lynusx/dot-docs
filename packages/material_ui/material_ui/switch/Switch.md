---
title: Switch
slug: Switch-class
---

一个 Material Design 开关组件。

用于切换单个设置项的开/关状态。

开关本身不维护任何状态。当开关的状态发生变化时，该组件会调用 [onChanged] 回调。使用开关的大多数组件会监听 [onChanged] 回调，并以新的 [value] 重建开关，以更新其视觉外观。

如果 [onChanged] 回调为 null，开关将被禁用（不响应输入）。被禁用的开关的滑块和轨道默认以灰色系渲染。可以通过 [inactiveThumbColor] 和 [inactiveTrackColor] 覆盖被禁用开关的默认外观。

祖先节点中必须有一个 [Material] 组件。

Material Design 3 提供了在 [Switch] 滑块上添加图标的选项。如果 [ThemeData.useMaterial3] 设为 true，用户可以使用 [Switch.thumbIcon] 根据 [Switch] 不同的 [WidgetState] 添加可选图标。

<callout-box>

此示例展示了一个可切换的 [Switch]。当滑块滑动到轨道的另一侧时，开关会在开/关状态之间切换。

{@macro material_ui.dartpad_guide}

{@example /example/lib/switch/switch.0.dart#body}

</callout-box>

<callout-box>

此示例展示了如何使用 [WidgetStateProperty] 类型的开关属性自定义 [Switch]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/switch/switch.1.dart#body}

</callout-box>

<callout-box>

此示例展示了如何使用 [Switch.thumbIcon] 属性在 [Switch] 的滑块上添加图标。

{@macro material_ui.dartpad_guide}

{@example /example/lib/switch/switch.2.dart#body}

</callout-box>

<callout-box>

此示例展示了如何使用所处环境中的 [CupertinoThemeData] 为原本会使用 iOS 默认样式的所有组件设置样式。

{@macro material_ui.dartpad_guide}

{@example /example/lib/switch/switch.3.dart#body}

</callout-box>

另请参阅：

- [SwitchListTile]，将此组件与 [ListTile] 结合，以便为开关添加标签。
- [Checkbox]，另一个具有相似语义的组件。
- [Radio]，用于在一组明确的取值中进行选择。
- [Slider]，用于在某个范围内选择一个值。
- [WidgetStateProperty]，一个接口，用于表示根据组件的 material 状态"解析"出不同取值的对象。
- <https://material.io/design/components/selection-controls.html#switches>

## 构造函数

### new

```dart
const Switch({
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
  WidgetStateProperty<double?>? trackOutlineWidth,
  WidgetStateProperty<Icon?>? thumbIcon,
  MaterialTapTargetSize? materialTapTargetSize,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  MouseCursor? mouseCursor,
  Color? focusColor,
  Color? hoverColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  FocusNode? focusNode,
  ValueChanged<bool>? onFocusChange,
  bool autofocus = false,
  EdgeInsetsGeometry? padding,
})
```

创建一个 Material Design 开关。

开关本身不维护任何状态。当开关的状态发生变化时，该组件会调用 [onChanged] 回调。使用开关的大多数组件会监听 [onChanged] 回调，并以新的 [value] 重建开关，以更新其视觉外观。

以下参数为必需参数：

- [value] 决定此开关是打开还是关闭状态。
- [onChanged] 在用户切换开关的开/关状态时被调用。

### adaptive

```dart
const Switch.adaptive({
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
  MaterialTapTargetSize? materialTapTargetSize,
  WidgetStateProperty<Color?>? thumbColor,
  WidgetStateProperty<Color?>? trackColor,
  WidgetStateProperty<Color?>? trackOutlineColor,
  WidgetStateProperty<double?>? trackOutlineWidth,
  WidgetStateProperty<Icon?>? thumbIcon,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  MouseCursor? mouseCursor,
  Color? focusColor,
  Color? hoverColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  FocusNode? focusNode,
  ValueChanged<bool>? onFocusChange,
  bool autofocus = false,
  EdgeInsetsGeometry? padding,
  bool? applyCupertinoTheme,
})
```

根据目标平台是否为 iOS 或 macOS 创建一个自适应的 [Switch]，遵循 Material Design 的[跨平台指南](https://material.io/design/platform-guidance/cross-platform-adaptation.html)。

当 [ThemeData.platform] 为 iOS 或 macOS 时，创建一个外观和交互都符合原生风格的开关，否则创建一个 Material Design 开关。

要提供一个仅由此工厂构造函数使用的自定义开关主题，可以为 [ThemeData] 的 `adaptations` 参数传入一个自定义的 `Adaptation<SwitchThemeData>` 类。在不希望使用此自适应构造函数时应用整体的 [ThemeData.switchTheme] 的情况下，这会很有用。

<callout-box>

此示例展示了如何创建并使用 [Adaptation] 的子类来定义自适应的 [SwitchThemeData]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/switch/switch.4.dart#body}

</callout-box>

目标平台基于当前 [Theme] 的 [ThemeData.platform]。

## 实例属性

### activeColor

{@template material_ui.switch.activeColor}
此开关打开时使用的颜色。
{@endtemplate}

默认值为 [ColorScheme.secondary]。

如果 [thumbColor] 在 [WidgetState.selected] 状态下返回非空颜色，则会改用该颜色。

### activeThumbColor

{@template material_ui.switch.activeThumbColor}
此开关打开时使用的颜色。
{@endtemplate}

默认值为 [ColorScheme.secondary]。

如果 [thumbColor] 在 [WidgetState.selected] 状态下返回非空颜色，则会改用该颜色。

### activeThumbImage

{@macro cupertino_ui.switch.activeThumbImage}

### activeTrackColor

{@template material_ui.switch.activeTrackColor}
此开关打开时轨道使用的颜色。
{@endtemplate}

默认值为不透明度设为 50% 的 [ColorScheme.secondary]。

如果 [trackColor] 在 [WidgetState.selected] 状态下返回非空颜色，则会改用该颜色。

### applyCupertinoTheme

{@macro cupertino_ui.CupertinoSwitch.applyTheme}

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### dragStartBehavior

{@macro cupertino_ui.CupertinoSwitch.dragStartBehavior}

### focusColor

按钮获得输入焦点时其 [Material] 使用的颜色。

如果 [overlayColor] 在 [WidgetState.focused] 状态下返回非空颜色，则会改用该颜色。

如果为 null，则在聚焦状态下使用 [SwitchThemeData.overlayColor] 的值。如果该值也为 null，则使用 [ThemeData.focusColor] 的值。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### hoverColor

指针悬停在按钮上方时其 [Material] 使用的颜色。

如果 [overlayColor] 在 [WidgetState.hovered] 状态下返回非空颜色，则会改用该颜色。

如果为 null，则在悬停状态下使用 [SwitchThemeData.overlayColor] 的值。如果该值也为 null，则使用 [ThemeData.hoverColor] 的值。

### inactiveThumbColor

{@template material_ui.switch.inactiveThumbColor}
此开关关闭时滑块使用的颜色。
{@endtemplate}

默认值为 Material Design 规范中描述的颜色。

如果 [thumbColor] 在默认状态下返回非空颜色，则会改用该颜色。

### inactiveThumbImage

{@macro cupertino_ui.switch.inactiveThumbImage}

### inactiveTrackColor

{@template material_ui.switch.inactiveTrackColor}
此开关关闭时轨道使用的颜色。
{@endtemplate}

默认值为 Material Design 规范中描述的颜色。

如果 [trackColor] 在默认状态下返回非空颜色，则会改用该颜色。

### materialTapTargetSize

{@template material_ui.switch.materialTapTargetSize}
配置点击目标的最小尺寸。
{@endtemplate}

如果为 null，则使用 [SwitchThemeData.materialTapTargetSize] 的值。如果该值也为 null，则使用 [ThemeData.materialTapTargetSize] 的值。

另请参阅：

- [MaterialTapTargetSize]，了解此属性如何影响点击目标。

### mouseCursor

{@template material_ui.switch.mouseCursor}
鼠标指针进入或悬停在此组件上方时使用的光标。

如果 [mouseCursor] 是一个 [WidgetStateMouseCursor]，则会通过 [WidgetStateProperty.resolve] 针对以下 [WidgetState] 取值进行解析：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。
  {@endtemplate}

如果为 null，则使用 [SwitchThemeData.mouseCursor] 的值。如果该值也为 null，则使用 [WidgetStateMouseCursor.clickable]。

### onActiveThumbImageError

{@macro cupertino_ui.switch.onActiveThumbImageError}

### onChanged

用户切换开关的开/关状态时调用。

开关会将新值传给此回调，但在父组件以新值重建开关之前，其状态实际上不会改变。

如果为 null，开关将以禁用状态显示。

传给 [onChanged] 的回调应使用 [State.setState] 方法更新父级 [StatefulWidget] 的状态，以便父组件被重建，例如：

```dart
Switch(
  value: _giveVerse,
  onChanged: (bool newValue) {
    setState(() {
      _giveVerse = newValue;
    });
  },
)
```

### onFocusChange

{@macro cupertino_ui.inkwell.onFocusChange}

### onInactiveThumbImageError

{@macro cupertino_ui.switch.onInactiveThumbImageError}

### overlayColor

{@template material_ui.switch.overlayColor}
此开关 [Material] 使用的颜色。

在以下状态下解析：

- [WidgetState.pressed]。
- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
  {@endtemplate}

如果为 null，则在按下、聚焦和悬停状态下分别使用带 [kRadialReactionAlpha] 透明度的 [activeThumbColor]、[focusColor] 和 [hoverColor]。如果该值也为 null，则使用 [SwitchThemeData.overlayColor] 的值。如果该值同样为 null，则在按下、聚焦和悬停状态下分别使用带 [kRadialReactionAlpha] 透明度的 [ColorScheme.secondary]、[ThemeData.focusColor] 和 [ThemeData.hoverColor]。

### padding

[Switch] 边界内围绕子组件的间距。

默认水平内边距为 4 像素。如果 [ThemeData.useMaterial3] 为 false，则默认没有内边距。

### splashRadius

{@template material_ui.switch.splashRadius}
圆形 [Material] 墨水响应的水波纹半径。
{@endtemplate}

如果为 null，则使用 [SwitchThemeData.splashRadius] 的值。如果该值也为 null，则使用 [kRadialReactionRadius]。

### thumbColor

{@template material_ui.switch.thumbColor}
此 [Switch] 滑块的颜色。

在以下状态下解析：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。

<callout-box>

此示例根据 [Switch] 当前的 [WidgetState] 解析 [thumbColor]，在 [WidgetState.disabled] 状态下提供不同的 [Color]。

```dart
Switch(
  value: true,
  onChanged: (bool value) { },
  thumbColor: WidgetStateProperty.resolveWith<Color>((Set<WidgetState> states) {
    if (states.contains(WidgetState.disabled)) {
      return Colors.orange.withValues(alpha: .48);
    }
    return Colors.orange;
  }),
)
```

</callout-box>
{@endtemplate}

如果为 null，则在选中状态下使用 [activeThumbColor]，在默认状态下使用 [inactiveThumbColor]。如果这些也为 null，则使用 [SwitchThemeData.thumbColor] 的值。如果该值也为 null，则使用以下颜色：

| 状态 | 浅色主题 | 深色主题 | |----------|-----------------------------------|-----------------------------------| | 默认 | `Colors.grey.shade50` | `Colors.grey.shade400` | | 选中 | [ColorScheme.secondary] | [ColorScheme.secondary] | | 禁用 | `Colors.grey.shade400` | `Colors.grey.shade800` |

### thumbIcon

{@template material_ui.switch.thumbIcon}
此开关滑块上使用的图标。

在以下状态下解析：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。

<callout-box>

此示例根据 [Switch] 当前的 [WidgetState] 解析 [thumbIcon]，在 [WidgetState.disabled] 状态下提供不同的 [Icon]。

```dart
Switch(
  value: true,
  onChanged: (bool value) { },
  thumbIcon: WidgetStateProperty.resolveWith<Icon?>((Set<WidgetState> states) {
    if (states.contains(WidgetState.disabled)) {
      return const Icon(Icons.close);
    }
    return null; // 所有其他状态都使用默认的 thumbIcon。
  }),
)
```

</callout-box>
{@endtemplate}

如果为 null，则使用 [SwitchThemeData.thumbIcon] 的值。如果该值也为 null，则 [Switch] 的滑块上不会有任何图标。

### trackColor

{@template material_ui.switch.trackColor}
此 [Switch] 轨道的颜色。

在以下状态下解析：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。

<callout-box>

此示例根据 [Switch] 当前的 [WidgetState] 解析 [trackColor]，在 [WidgetState.disabled] 状态下提供不同的 [Color]。

```dart
Switch(
  value: true,
  onChanged: (bool value) { },
  thumbColor: WidgetStateProperty.resolveWith<Color>((Set<WidgetState> states) {
    if (states.contains(WidgetState.disabled)) {
      return Colors.orange.withValues(alpha: .48);
    }
    return Colors.orange;
  }),
)
```

</callout-box>
{@endtemplate}

如果为 null，则在选中状态下使用 [activeTrackColor]，在默认状态下使用 [inactiveTrackColor]。如果这些也为 null，则使用 [SwitchThemeData.trackColor] 的值。如果该值也为 null，则使用以下颜色：

| 状态 | 浅色主题 | 深色主题 | |----------|---------------------------------|---------------------------------| | 默认 | `Color(0x52000000)` | `Colors.white30` | | 选中 | 带 `0x80` 透明度的 [activeThumbColor] | 带 `0x80` 透明度的 [activeThumbColor] | | 禁用 | `Colors.black12` | `Colors.white10` |

### trackOutlineColor

{@template material_ui.switch.trackOutlineColor}
此 [Switch] 轨道的轮廓颜色。

在以下状态下解析：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。

<callout-box>

此示例根据 [Switch] 当前的 [WidgetState] 解析 [trackOutlineColor]，在 [WidgetState.disabled] 状态下提供不同的 [Color]。

```dart
Switch(
  value: true,
  onChanged: (bool value) { },
  trackOutlineColor: WidgetStateProperty.resolveWith<Color?>((Set<WidgetState> states) {
    if (states.contains(WidgetState.disabled)) {
      return Colors.orange.withValues(alpha: .48);
    }
    return null; // 使用默认颜色。
  }),
)
```

</callout-box>
{@endtemplate}

在 Material 3 中，轮廓颜色在选中状态下默认为透明，在未选中状态下默认为 [ColorScheme.outline]。在 Material 2 中，[Switch] 轨道默认没有轮廓。

### trackOutlineWidth

{@template material_ui.switch.trackOutlineWidth}
此 [Switch] 轨道的轮廓宽度。

在以下状态下解析：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。

<callout-box>

此示例根据 [Switch] 当前的 [WidgetState] 解析 [trackOutlineWidth]，在 [WidgetState.disabled] 状态下提供不同的轮廓宽度。

```dart
Switch(
  value: true,
  onChanged: (bool value) { },
  trackOutlineWidth: WidgetStateProperty.resolveWith<double?>((Set<WidgetState> states) {
    if (states.contains(WidgetState.disabled)) {
      return 5.0;
    }
    return null; // 使用默认宽度。
  }),
)
```

</callout-box>
{@endtemplate}

默认值为 2.0。

### value

此开关是打开还是关闭状态。
