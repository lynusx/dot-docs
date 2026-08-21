---
title: ToggleButtons
slug: ToggleButtons-class
---

一组切换按钮。

[children] 列表沿 [direction] 排布。每个按钮的状态由 [isSelected] 控制，这是一个布尔值列表，用于确定按钮处于未选中还是选中状态。两者按列表中的索引相互对应。[isSelected] 的长度必须与 [children] 列表的长度一致。

此组件有一个 Material 3 版本 [SegmentedButton]，对于配置为使用 Material 3 的应用程序（参见 [ThemeData.useMaterial3]），更推荐使用该组件。

可在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=kVEguaQWGAY)了解 [ToggleButtons] 的更多信息。

## 迁移到 [SegmentedButton]

此组件有一个 Material 3 版本 [SegmentedButton]，对于配置为使用 Material 3 的应用程序（参见 [ThemeData.useMaterial3]），更推荐使用该组件。[SegmentedButton] 组件的视觉效果略有不同，更多详情请参阅 Material 3 规范：<https://m3.material.io/components/segmented-buttons/overview>。[SegmentedButton] 组件的 API 也略有差异。[ToggleButtons] 组件可以持有一个组件列表，而 [SegmentedButton] 组件持有的是一个带有类型值的 [ButtonSegment] 列表。[ToggleButtons] 使用一个布尔值列表来确定每个按钮的选中状态，而 [SegmentedButton] 则使用一组类型值来确定每个分段的选中状态。[SegmentedButton.style] 是一个 [ButtonStyle] 样式字段，可用于自定义整个分段按钮及各个分段。

<callout-box>

此示例展示了如何将支持多选或不选的 [ToggleButtons] 迁移为支持多选或不选的 [SegmentedButton]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/toggle_buttons/toggle_buttons.1.dart#body}

</callout-box>

<callout-box>

此示例展示了 [ToggleButtons] 在各种配置下的效果。

{@macro material_ui.dartpad_guide}

{@example /example/lib/toggle_buttons/toggle_buttons.0.dart#body}

</callout-box>

## 自定义切换按钮

每个切换按钮的行为都可以通过 [onPressed] 回调进行配置，该回调可以按需更新 [isSelected] 列表。

{@animation 700 150 https://flutter.github.io/assets-for-api-docs/assets/material/toggle_buttons_simple.mp4}

以下实现允许同时选中多个按钮，且不要求必须有按钮被选中。

```dart
ToggleButtons(
  isSelected: isSelected,
  onPressed: (int index) {
    setState(() {
      isSelected[index] = !isSelected[index];
    });
  },
  children: const <Widget>[
    Icon(Icons.ac_unit),
    Icon(Icons.call),
    Icon(Icons.cake),
  ],
),
```

{@animation 700 150 https://flutter.github.io/assets-for-api-docs/assets/material/toggle_buttons_required_mutually_exclusive.mp4}

以下实现要求互斥选择，且至少要有一个选中项。这里假设 [isSelected] 已正确初始化，其中已有一项被选中。

```dart
ToggleButtons(
  isSelected: isSelected,
  onPressed: (int index) {
    setState(() {
      for (int buttonIndex = 0; buttonIndex < isSelected.length; buttonIndex++) {
        if (buttonIndex == index) {
          isSelected[buttonIndex] = true;
        } else {
          isSelected[buttonIndex] = false;
        }
      }
    });
  },
  children: const <Widget>[
    Icon(Icons.ac_unit),
    Icon(Icons.call),
    Icon(Icons.cake),
  ],
),
```

{@animation 700 150 https://flutter.github.io/assets-for-api-docs/assets/material/toggle_buttons_mutually_exclusive.mp4}

以下实现要求互斥选择，但允许没有任何按钮被选中。

```dart
ToggleButtons(
  isSelected: isSelected,
  onPressed: (int index) {
    setState(() {
      for (int buttonIndex = 0; buttonIndex < isSelected.length; buttonIndex++) {
        if (buttonIndex == index) {
          isSelected[buttonIndex] = !isSelected[buttonIndex];
        } else {
          isSelected[buttonIndex] = false;
        }
      }
    });
  },
  children: const <Widget>[
    Icon(Icons.ac_unit),
    Icon(Icons.call),
    Icon(Icons.cake),
  ],
),
```

{@animation 700 150 https://flutter.github.io/assets-for-api-docs/assets/material/toggle_buttons_required.mp4}

以下实现允许同时选中多个按钮，且至少要有一个选中项。这里假设 [isSelected] 已正确初始化，其中已有一项被选中。

```dart
ToggleButtons(
  isSelected: isSelected,
  onPressed: (int index) {
    int count = 0;
    for (final bool value in isSelected) {
      if (value) {
        count += 1;
      }
    }
    if (isSelected[index] && count < 2) {
      return;
    }
    setState(() {
      isSelected[index] = !isSelected[index];
    });
  },
  children: const <Widget>[
    Icon(Icons.ac_unit),
    Icon(Icons.call),
    Icon(Icons.cake),
  ],
),
```

## 切换按钮的边框

默认情况下，切换按钮会有一条 1 逻辑像素的实线边框，环绕自身并分隔各个按钮。切换按钮边框的颜色、宽度和圆角半径均可配置。

按钮被选中时，边框颜色由 [selectedBorderColor] 决定；按钮被禁用时，边框颜色由 [disabledBorderColor] 决定；按钮处于启用状态时，则使用 [borderColor]。

要移除边框，请将 [renderBorder] 设置为 false。将 [borderWidth] 设置为 0.0 会产生一条发丝边框。有关发丝边框的更多信息，请参阅 [BorderSide.width]。

另请参阅：

- <https://material.io/design/components/buttons.html#toggle-button>

## 构造函数

### new

```dart
const ToggleButtons({
  super.key,
  required List<Widget> children,
  required List<bool> isSelected,
  void Function(int index)? onPressed,
  MouseCursor? mouseCursor,
  MaterialTapTargetSize? tapTargetSize,
  TextStyle? textStyle,
  BoxConstraints? constraints,
  Color? color,
  Color? selectedColor,
  Color? disabledColor,
  Color? fillColor,
  Color? focusColor,
  Color? highlightColor,
  Color? hoverColor,
  Color? splashColor,
  List<FocusNode>? focusNodes,
  bool renderBorder = true,
  Color? borderColor,
  Color? selectedBorderColor,
  Color? disabledBorderColor,
  BorderRadius? borderRadius,
  double? borderWidth,
  Axis direction = Axis.horizontal,
  VerticalDirection verticalDirection = VerticalDirection.down,
})
```

创建一组切换按钮。

它会沿 [direction] 显示以 [children] 的 [List] 形式提供的组件。每个按钮的状态由 [isSelected] 控制，这是一个布尔值列表，用于确定按钮处于活动、禁用还是选中状态。两者按列表中的索引相互对应。[isSelected] 的长度必须与 [children] 列表的长度一致。

[children] 和 [isSelected] 属性参数都是必需的。

[focusNodes] 参数必须为空，或是一个节点列表。如果 [direction] 为 [Axis.vertical]，则 [verticalDirection] 不能为空。

## 实例属性

### borderColor

切换按钮处于启用且未选中状态时显示的边框颜色。

如果此属性为空，则使用 ToggleButtonTheme.of(context).borderColor。如果 [ToggleButtonsThemeData.borderColor] 也为空，则使用 Theme.of(context).colorScheme.onSurface。

### borderRadius

边框圆角的半径。

如果此属性为空，则使用 ToggleButtonTheme.of(context).borderRadius。如果 [ToggleButtonsThemeData.borderRadius] 也为空，则按钮默认使用非圆角边框。

### borderWidth

环绕每个切换按钮的边框宽度。

此设置既适用于外围较大的边框，也适用于各切换按钮之间渲染的边框。

要渲染发丝边框（一个物理像素），请将 borderWidth 设置为 0.0。有关发丝边框的更多详情，请参阅 [BorderSide.width]。

要完全省略边框，请将 [renderBorder] 设置为 false。

如果此属性为空，则使用 ToggleButtonTheme.of(context).borderWidth。如果 [ToggleButtonsThemeData.borderWidth] 也为空，则使用宽度 1.0。

### children

切换按钮组件。

这些通常是 [Icon] 或 [Text] 组件。每个组件的布尔选中状态由对应的 [isSelected] 列表项定义。

children 的长度必须与 [isSelected] 的长度一致。如果 [focusNodes] 非空，则 children 的长度也必须与 [focusNodes] 的长度一致。

### color

按钮处于启用且未选中状态时，其后代 [Text] 和 [Icon] 组件的颜色。

如果 [onPressed] 非空，则此颜色会用于 [isSelected] 中值为 false 的项。

如果此属性为空，则使用 ToggleButtonTheme.of(context).color。如果 [ToggleButtonsThemeData.color] 也为空，则使用 Theme.of(context).colorScheme.onSurface。

### constraints

定义按钮的尺寸。

通常用于约束按钮的最小尺寸。

如果此属性为空，则使用 BoxConstraints(minWidth: 48.0, minHeight: 48.0)。

### direction

按钮排布的方向。

默认为 [Axis.horizontal]。

### disabledBorderColor

切换按钮处于禁用状态时显示的边框颜色。

如果此属性为空，则使用 ToggleButtonTheme.of(context).disabledBorderColor。如果 [ToggleButtonsThemeData.disabledBorderColor] 也为空，则使用 Theme.of(context).disabledBorderColor。

### disabledColor

按钮处于禁用状态时，其后代 [Text] 和 [Icon] 组件的颜色。

如果 [onPressed] 为空，则会使用此颜色。

如果此属性为空，则使用 ToggleButtonTheme.of(context).disabledColor。如果 [ToggleButtonsThemeData.disabledColor] 也为空，则使用 Theme.of(context).colorScheme.onSurface.withOpacity(0.38)。

### fillColor

选中切换按钮的填充颜色。

如果此属性为空，则使用 ToggleButtonTheme.of(context).fillColor。如果 [ToggleButtonsThemeData.fillColor] 也为空，则填充颜色为空。

如果 fillColor 是一个 [WidgetStateProperty<Color>]，则会针对以下 [WidgetState] 使用 [WidgetStateProperty.resolve]：

- [WidgetState.disabled]
- [WidgetState.selected]

### focusColor

按钮获得输入焦点时用于填充按钮的颜色。

如果此属性为空，则使用 ToggleButtonTheme.of(context).focusColor。如果 [ToggleButtonsThemeData.focusColor] 也为空，则使用 Theme.of(context).focusColor。

### focusNodes

与每个切换按钮相对应的 [FocusNode] 列表。

焦点用于确定哪个组件应受键盘事件的影响。焦点树会跟踪用户当前聚焦的是哪个组件。

如果非空，则 focusNodes 的长度必须与 [children] 的长度一致。

有关焦点节点使用方式的更多信息，请参阅 [FocusNode]。

### highlightColor

按钮的 [InkWell] 的高亮颜色。

如果此属性为空，则使用 ToggleButtonTheme.of(context).highlightColor。如果 [ToggleButtonsThemeData.highlightColor] 也为空，则使用 Theme.of(context).highlightColor。

### hoverColor

指针悬停在按钮上时用于填充按钮的颜色。

如果此属性为空，则使用 ToggleButtonTheme.of(context).hoverColor。如果 [ToggleButtonsThemeData.hoverColor] 也为空，则使用 Theme.of(context).hoverColor。

### isSelected

每个切换按钮对应的选中状态。

此列表中的每个值都表示同一索引处 [children] 组件的选中状态。

[isSelected] 的长度必须与 [children] 的长度一致。

### mouseCursor

{@macro material_ui.RawMaterialButton.mouseCursor}

如果此属性为空，则使用 [WidgetStateMouseCursor.adaptiveClickable]。

### onPressed

按钮被点击时调用的回调。

回调的 index 参数是被点击或以其他方式激活的按钮的索引。

当此回调为空时，所有切换按钮都会被禁用。

### renderBorder

是否在每个切换按钮周围渲染边框。

为 true 时，会渲染一条具有 [borderWidth]、[borderRadius] 和相应边框颜色的边框。否则，不渲染任何边框。

### selectedBorderColor

切换按钮被选中时显示的边框颜色。

如果此属性为空，则使用 ToggleButtonTheme.of(context).selectedBorderColor。如果 [ToggleButtonsThemeData.selectedBorderColor] 也为空，则使用 Theme.of(context).colorScheme.primary。

### selectedColor

按钮被选中时，其后代 [Text] 和 [Icon] 组件的颜色。

如果 [onPressed] 非空，则此颜色会用于 [isSelected] 中值为 true 的项。

如果此属性为空，则使用 ToggleButtonTheme.of(context).selectedColor。如果 [ToggleButtonsThemeData.selectedColor] 也为空，则使用 Theme.of(context).colorScheme.primary。

### splashColor

按钮的 [InkWell] 的水波纹颜色。

如果此属性为空，则使用 ToggleButtonTheme.of(context).splashColor。如果 [ToggleButtonsThemeData.splashColor] 也为空，则使用 Theme.of(context).splashColor。

### tapTargetSize

配置按钮可被按下区域的最小尺寸。

如果 [tapTargetSize] 大于 [constraints]，则按钮会包含一个响应点击的透明外边距。

默认为 [ThemeData.materialTapTargetSize]。

### textStyle

应用于这些切换按钮中任何文本的 [TextStyle]。

[TextStyle.color] 会被忽略，并根据按钮处于活动、选中还是禁用状态，替换为 [color]、[selectedColor] 或 [disabledColor]。

### verticalDirection

如果 [direction] 为 [Axis.vertical]，此参数决定按钮布局时是从上到下的第一个子组件开始，还是从最后一个子组件开始。
