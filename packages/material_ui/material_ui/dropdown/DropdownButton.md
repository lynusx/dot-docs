---
title: DropdownButton
slug: DropdownButton-class
---

一个用于从列表中选择项目的 Material Design 按钮。

下拉按钮让用户从多个项目中进行选择。该按钮显示当前选中的项目，以及一个用于打开菜单以选择其他项目的箭头。

## 迁移到 [DropdownMenu]

此组件有一个 Material 3 版本 [DropdownMenu]，对于配置为使用 Material 3（参见 [ThemeData.useMaterial3]）的应用，更推荐使用它。[DropdownMenu] 组件的视觉效果略有不同，更多详情参见 Material 3 规范：<https://m3.material.io/components/menus/guidelines>。

[DropdownMenu] 组件的 API 也略有不同。要从 [DropdownButton] 迁移到 [DropdownMenu]，需要做以下改动：

1. 不再使用接受 [DropdownMenuItem] 列表的 [DropdownButton.items]，而是使用接受 [DropdownMenuEntry] 列表的 [DropdownMenu.dropdownMenuEntries]。

2. 不再使用 [DropdownButton.onChanged]，而是使用 [DropdownMenu.onSelected]，这同样是一个在用户选择某一项时被调用的回调。

3. 在 [DropdownMenu] 中，不需要在应用状态中追踪当前选中项。因此，不必在 [DropdownButton.value] 属性中追踪当前选中项，而是可以将 [DropdownMenu.initialSelection] 属性设置为用户执行任何操作之前应被选中的项目。

4. 可能还需要调整 [DropdownMenu] 的样式，详情参见 [DropdownMenu] 构造函数中的属性。

有关从 [DropdownButton] 迁移到 [DropdownMenu] 的示例，参见下面的示例代码。

## 使用 [DropdownButton]

在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=ZzQ_PWrFihg) 上了解更多有关 [DropdownButton] 的信息。

其中一个祖先必须是 [Material] 组件，通常由应用的 [Scaffold] 提供。

类型 `T` 是每个下拉项所代表 [value] 的类型。给定菜单中的所有条目必须表示类型一致的值。通常使用枚举。[items] 中的每个 [DropdownMenuItem] 都必须使用相同的类型参数进行特化。

[onChanged] 回调应更新定义下拉框值的状态变量，还应调用 [State.setState]，以使用新值重建下拉框。

<callout-box>

此示例展示了一个带有大箭头图标、紫色文本样式和粗体紫色下划线的 [DropdownButton]，其值为“One”“Two”“Three”或“Four”之一。

![](https://flutter.github.io/assets-for-api-docs/assets/material/dropdown_button.png)

{@macro material_ui.dartpad_guide}

{@example /example/lib/dropdown/dropdown_button.0.dart#body}

</callout-box>

如果 [onChanged] 回调为 null，或者 [items] 列表为 null，则下拉按钮将被禁用，即其箭头会以灰色显示，且不响应输入。禁用的按钮如果 [disabledHint] 非空，则会显示该组件。但如果 [disabledHint] 为 null 且 [hint] 非空，则会改为显示 [hint] 组件。

<callout-box>

此示例展示了如何将上面的 [DropdownButton] 改写为使用 [DropdownMenu]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/dropdown_menu/dropdown_menu.1.dart#body}

</callout-box>

另请参阅：

- [DropdownButtonFormField]，与 [Form] 组件集成。
- [DropdownMenuItem]，用于表示 [items] 的类。
- [DropdownButtonHideUnderline]，阻止其后代下拉按钮显示下划线。
- [ElevatedButton]、[TextButton]，触发单个操作的普通按钮。
- <https://material.io/design/components/menus.html#dropdown-menu>

## 构造函数

### new

```dart
DropdownButton({
  super.key,
  required List<DropdownMenuItem<T>>? items,
  DropdownButtonBuilder? selectedItemBuilder,
  T? value,
  Widget? hint,
  Widget? disabledHint,
  required ValueChanged<T?>? onChanged,
  VoidCallback? onTap,
  int elevation = 8,
  TextStyle? style,
  Widget? underline,
  Widget? icon,
  Color? iconDisabledColor,
  Color? iconEnabledColor,
  double iconSize = 24.0,
  bool isDense = false,
  bool isExpanded = false,
  double? itemHeight = kMinInteractiveDimension,
  double? menuWidth,
  Color? focusColor,
  FocusNode? focusNode,
  bool autofocus = false,
  Color? dropdownColor,
  double? menuMaxHeight,
  bool? enableFeedback,
  AlignmentGeometry alignment = AlignmentDirectional.centerStart,
  BorderRadius? borderRadius,
  EdgeInsetsGeometry? padding,
  bool barrierDismissible = true,
  MouseCursor? mouseCursor,
  MouseCursor? dropdownMenuItemMouseCursor,
})
```

创建一个下拉按钮。

[items] 中的值必须各不相同。如果 [value] 非 null，则它必须等于某一个 [DropdownMenuItem] 的值。如果 [items] 或 [onChanged] 为 null，按钮将被禁用，向下箭头会显示为灰色。

如果 [value] 为 null 且按钮已启用，则会在 [hint] 非空时显示它。

如果 [value] 为 null 且按钮已禁用，则会在 [disabledHint] 非空时显示它。如果 [disabledHint] 为 null，则会在 [hint] 非空时显示它。

[dropdownColor] 参数指定下拉框打开时的背景颜色。如果为 null，将改为使用当前主题的 [ThemeData.canvasColor]。

## 实例属性

### alignment

定义提示文本或已选中项在按钮内的定位方式。

默认值为 [AlignmentDirectional.centerStart]。

另请参阅：

- [Alignment]，一个包含便捷常量的类，通常用于指定 [AlignmentGeometry]。
- [AlignmentDirectional]，与 [Alignment] 类似，用于指定相对文本方向的对齐方式。

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### barrierDismissible

决定点击下拉框外部是否会关闭它。

默认值为 `true`。

### borderRadius

定义菜单圆角矩形形状的圆角半径。

### disabledHint

下拉框禁用时显示的首选占位组件。

如果 [value] 为 null，且下拉框已禁用（[items] 或 [onChanged] 为 null），则此组件会作为下拉按钮值的占位符显示。

### dropdownColor

下拉框的背景颜色。

如果未提供，将改为使用主题的 [ThemeData.canvasColor]。

### dropdownMenuItemMouseCursor

鼠标指针进入或悬停在此按钮的 [items] 上时使用的光标。

{@macro material_ui.InkWell.mouseCursor}

如果此属性为 null，将使用 [WidgetStateMouseCursor.adaptiveClickable]。

### elevation

菜单打开时所处的 z 坐标。

以下高度值有对应的预设阴影：1、2、3、4、6、8、9、12、16 和 24。参见 [kElevationToShadow]。

默认值为 8，是下拉按钮适用的高度值。

### enableFeedback

检测到的手势是否应提供声音和/或触觉反馈。

例如在 Android 上，启用反馈后，点击会产生咔嗒声，长按会产生短促振动。

默认启用平台特定的反馈。

另请参阅：

- [Feedback]，用于为特定操作提供平台特定的反馈。

### focusColor

按钮获得输入焦点时，其 [Material] 使用的颜色。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### hint

下拉按钮显示的占位组件。

如果 [value] 为 null 且下拉框已启用（[items] 和 [onChanged] 均非空），则此组件会作为下拉按钮值的占位符显示。

如果 [value] 为 null，下拉框已禁用，且 [disabledHint] 为 null，则此组件会被用作占位符。

### icon

用于下拉按钮图标的组件。

默认值为使用 [Icons.arrow_drop_down] 字形的 [Icon]。

### iconDisabledColor

当此按钮禁用时（即 [onChanged] 为 null 时），[icon] 后代中任何 [Icon] 的颜色。

当主题的 [ThemeData.brightness] 为 [Brightness.light] 时，默认值为 [Colors.grey] 的 [MaterialColor.shade400]；为 [Brightness.dark] 时，默认值为 [Colors.white10]。

### iconEnabledColor

当此按钮启用时（即已定义 [onChanged] 时），[icon] 后代中任何 [Icon] 的颜色。

当主题的 [ThemeData.brightness] 为 [Brightness.light] 时，默认值为 [Colors.grey] 的 [MaterialColor.shade700]；为 [Brightness.dark] 时，默认值为 [Colors.white70]。

### iconSize

下拉按钮向下箭头图标按钮所使用的大小。

默认值为 24.0。

### isDense

减小按钮的高度。

默认情况下，此按钮的高度与其菜单项的高度相同。如果 isDense 为 true，按钮的高度会减小约一半。当按钮嵌入在带有自身装饰的容器（如 [InputDecorator]）中时，此属性会很有用。

### isExpanded

设置下拉框内部内容在水平方向上填满其父级。

默认情况下，此按钮的内部宽度是其内容的最小尺寸。如果 [isExpanded] 为 true，内部宽度会扩展以填满其外层容器。

### itemHeight

如果为 null，则菜单项的高度将根据每个菜单项的固有高度而变化。

默认值为 [kMinInteractiveDimension]，这也是菜单项的最小高度。

如果此值为 null，且菜单没有足够的垂直空间，则菜单的初始滚动偏移量可能无法使选中项与下拉按钮对齐。这是因为在这种情况下，初始滚动偏移量是按所有菜单项高度均为 [kMinInteractiveDimension] 计算的。

### items

用户可选择的项目列表。

如果 [onChanged] 回调为 null，或者项目列表为 null，则下拉按钮将被禁用，即其箭头会以灰色显示，且不响应输入。

### menuMaxHeight

菜单的最大高度。

菜单的最大高度必须比应用视图的高度至少少一行的高度。这样可以确保在简单菜单之外存在可点击区域，供用户关闭菜单。

如果此属性设置的值超过上述最大允许高度阈值，则菜单默认在顶部和底部各填充一个菜单项高度的内边距。

### menuWidth

菜单的宽度。

如果未提供，菜单的宽度即为下拉按钮的宽度。

### mouseCursor

鼠标指针进入或悬停在此按钮上时使用的光标。

{@macro material_ui.InkWell.mouseCursor}

如果此属性为 null，将使用 [WidgetStateMouseCursor.adaptiveClickable]。

### onChanged

{@template material_ui.dropdownButton.onChanged}
用户选择某一项时调用。

如果 [onChanged] 回调为 null，或者 [DropdownButton.items] 列表为 null，则下拉按钮将被禁用，即其箭头会以灰色显示，且不响应输入。禁用的按钮如果 [DropdownButton.disabledHint] 非空，则会显示该组件。如果 [DropdownButton.disabledHint] 也为 null，但 [DropdownButton.hint] 非空，则会改为显示 [DropdownButton.hint]。
{@endtemplate}

### onTap

下拉按钮被点击时调用。

这与 [onChanged] 不同，后者在用户从下拉框中选择某一项时调用。

如果下拉按钮已禁用，则不会调用此回调。

### padding

下拉框组件可见部分周围的内边距。

随着内边距增大，[DropdownButton] 的尺寸也会随之增大。内边距被包含在下拉框组件的可点击区域内，因此这可以使组件更容易被点击。

与自定义边框搭配使用时，内边距会很有用。可点击区域会与边框保持齐平，而外部的 [Padding] 组件则会留下一个不可点击的间隙。

### selectedItemBuilder

用于自定义与 [items] 中的 [DropdownMenuItem] 相对应的下拉按钮的构建器。

当选中某个 [DropdownMenuItem] 时，从此列表中显示的组件对应于 [items] 中相同索引处的 [DropdownMenuItem]。

<callout-box>

此示例展示了一个 `DropdownButton`，其按钮上使用了与 [DropdownMenuItem] 对应但内容不同的 [Text]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/dropdown/dropdown_button.selected_item_builder.0.dart#body}

</callout-box>

如果此回调为 null，将显示 [items] 中与 [value] 匹配的 [DropdownMenuItem]。

此构建器返回的组件列表长度必须与 [items] 列表完全一致。

### style

下拉按钮及点击按钮后出现的下拉菜单中，文本所使用的文本样式。

要为下拉按钮内显示的选中项使用单独的文本样式，考虑使用 [selectedItemBuilder]。

<callout-box>

此示例展示了一个 `DropdownButton`，其下拉按钮的文本样式与其菜单项不同。

{@macro material_ui.dartpad_guide}

{@example /example/lib/dropdown/dropdown_button.style.0.dart#body}

</callout-box>

默认值为当前 [Theme] 的当前 [ThemeData.textTheme] 中的 [TextTheme.titleMedium] 值。

### underline

用于绘制下拉按钮下划线的组件。

默认值为宽度 0.0、颜色 0xFFBDBDBD 的底部边框。

### value

当前选中 [DropdownMenuItem] 的值。

如果 [value] 为 null 且按钮已启用，则会在 [hint] 非空时显示它。

如果 [value] 为 null 且按钮已禁用，则会在 [disabledHint] 非空时显示它。如果 [disabledHint] 为 null，则会在 [hint] 非空时显示它。
