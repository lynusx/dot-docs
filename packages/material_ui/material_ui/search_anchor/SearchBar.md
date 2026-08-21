---
title: SearchBar
slug: SearchBar-class
---

一个 Material Design 搜索栏。

[SearchBar] 的外观类似 [TextField]。点击 SearchBar 通常会显示一个"搜索视图"路由：该路由顶部是搜索栏，下方是搜索栏文本的建议补全列表。[SearchBar] 通常由 [SearchAnchor.builder] 创建。该构建器提供一个 [SearchController]，供搜索栏的 [SearchBar.onTap] 或 [SearchBar.onChanged] 回调用来显示搜索视图，并在用户选择建议项时将其隐藏。

对于 [TextDirection.ltr]，[leading] 组件位于栏的左侧，通常应包含导航操作（例如菜单或向上箭头），或一个无实际功能的搜索图标。

[trailing] 是一个可选列表，显示在搜索栏的另一端，通常只包含一到两个操作图标。这些操作可以代表其他搜索方式（例如语音搜索）、一个独立的高层级操作（例如当前位置），或一个溢出菜单。

<callout-box>

此示例展示了如何将 [SearchBar] 用作 [SearchAnchor.builder] 属性的返回值。该 [SearchBar] 还包含一个前置搜索图标和一个用于切换明暗模式的后置操作。

{@macro material_ui.dartpad_guide}

{@example /example/lib/search_anchor/search_bar.0.dart#body}

</callout-box>

另请参阅：

- [SearchAnchor]，通常使用 [IconButton] 或 [SearchBar] 来管理"搜索视图"路由的组件。
- [SearchBarTheme]，覆盖搜索栏默认配置的组件。
- [SearchViewTheme]，覆盖搜索视图默认配置的组件。

## 构造函数

### new

```dart
const SearchBar({
  super.key,
  TextEditingController? controller,
  FocusNode? focusNode,
  String? hintText,
  Widget? leading,
  Iterable<Widget>? trailing,
  GestureTapCallback? onTap,
  TapRegionCallback? onTapOutside,
  ValueChanged<String>? onChanged,
  ValueChanged<String>? onSubmitted,
  BoxConstraints? constraints,
  WidgetStateProperty<double?>? elevation,
  WidgetStateProperty<Color?>? backgroundColor,
  WidgetStateProperty<Color?>? shadowColor,
  WidgetStateProperty<Color?>? surfaceTintColor,
  WidgetStateProperty<Color?>? overlayColor,
  WidgetStateProperty<BorderSide?>? side,
  WidgetStateProperty<OutlinedBorder?>? shape,
  WidgetStateProperty<EdgeInsetsGeometry?>? padding,
  WidgetStateProperty<TextStyle?>? textStyle,
  WidgetStateProperty<TextStyle?>? hintStyle,
  TextCapitalization? textCapitalization,
  bool enabled = true,
  bool autoFocus = false,
  TextInputAction? textInputAction,
  TextInputType? keyboardType,
  EdgeInsets scrollPadding = const EdgeInsets.all(20.0),
  EditableTextContextMenuBuilder? contextMenuBuilder =
      _defaultContextMenuBuilder,
  bool readOnly = false,
  SmartDashesType? smartDashesType,
  SmartQuotesType? smartQuotesType,
})
```

创建一个 Material Design 搜索栏。

## 实例属性

### autoFocus

{@macro flutter.widgets.editableText.autofocus}

### backgroundColor

搜索栏的背景填充颜色。

如果为 null，则使用 [SearchBarThemeData.backgroundColor] 的值。如果该值也为 null，则默认值为 [ColorScheme.surfaceContainerHigh]。

### constraints

搜索栏的可选尺寸约束。

如果为 null，则使用 [SearchBarThemeData.constraints] 的值。如果该值也为 null，则约束默认为：

```dart
const BoxConstraints(minWidth: 360.0, maxWidth: 800.0, minHeight: 56.0)
```

### contextMenuBuilder

{@macro flutter.widgets.EditableText.contextMenuBuilder}

如果未提供，将根据平台构建一个默认菜单。

另请参阅：

- [AdaptiveTextSelectionToolbar]，默认构建时使用的组件。
- [BrowserContextMenu]，可用于在 web 上禁用浏览器的上下文菜单，改为显示 Flutter 渲染的上下文菜单。

### controller

控制搜索栏文本框中正在编辑的文本。

如果为 null，此组件会创建自己的 [TextEditingController]。

### elevation

搜索栏 [Material] 的层级高度。

如果为 null，则使用 [SearchBarThemeData.elevation] 的值。如果该值也为 null，默认值为 6.0。

### enabled

此组件当前是否可交互。

为 false 时，此组件会忽略点击操作并显示为变暗状态。

默认值为 true。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### hintStyle

[hintText] 使用的样式。

如果为 null，则使用 [SearchBarThemeData.hintStyle] 的值。如果该值也为 null，则使用 [textStyle] 的值。如果该值也为 null，默认使用当前 [Theme] 的 `bodyLarge` 文本样式，默认文本颜色为 [ColorScheme.onSurfaceVariant]。

### hintText

提示该字段接受何种输入的文本。

当输入为空时，显示在可输入文本的相同位置。

默认值为 null。

### keyboardType

键盘所使用的操作按钮类型。

默认为 [TextField] 中指定的默认值。

### leading

显示在文本输入框之前的组件。

通常 [leading] 组件是一个 [Icon] 或 [IconButton]。

### onChanged

用户输入时调用。

### onSubmitted

当用户表示已完成字段中文本的编辑时调用。

### onTap

用户点击此搜索栏时调用。

### onTapOutside

用户点击搜索栏之外的区域时调用。

### overlayColor

通常用于表示搜索栏处于聚焦、悬停或按下状态的高亮颜色。

### padding

搜索栏边界与其内容之间的内边距。

如果为 null，则使用 [SearchBarThemeData.padding] 的值。如果该值也为 null，则默认水平方向为 16.0。

### readOnly

{@macro flutter.widgets.editableText.readOnly}

### scrollPadding

{@macro flutter.widgets.editableText.scrollPadding}

### shadowColor

搜索栏 [Material] 的阴影颜色。

如果为 null，则使用 [SearchBarThemeData.shadowColor] 的值。如果该值也为 null，则默认值为 [ColorScheme.shadow]。

### shape

搜索栏底层 [Material] 的形状。

此形状与 [side] 结合，构成带有轮廓线的形状。

如果为 null，则使用 [SearchBarThemeData.shape] 的值。如果该值也为 null，默认值为 [StadiumBorder]。

### side

搜索栏轮廓线的颜色和粗细。

此值与 [shape] 结合，构成带有轮廓线的形状。

如果为 null，则使用 [SearchBarThemeData.side] 的值。如果该值也为 null，搜索栏默认没有轮廓线。

### smartDashesType

配置此 [SearchBar] 所使用的文本框如何处理智能短划线。

例如，启用后，双连字符（`--`）在 iOS 上可能会自动替换为长破折号（`—`）。

默认值为 [SmartDashesType.enabled]。

另请参阅：

- [TextField.smartDashesType]，在独立的 [TextField] 上提供相同的配置选项。

### smartQuotesType

配置此 [SearchBar] 所使用的文本框如何处理智能引号。

例如，启用后，直引号（`"`）在 iOS 上可能会自动替换为弯引号（`“ ”`）。

默认值为 [SmartQuotesType.enabled]。

另请参阅：

- [TextField.smartQuotesType]，在独立的 [TextField] 上提供相同的配置选项。

### surfaceTintColor

搜索栏 [Material] 的表面色调颜色。

不建议使用此属性。[Material 3 规范](https://m3.material.io/styles/color/the-color-system/color-roles) 在其 [ColorScheme] 中引入了一套基于色调的 surface 和 surface container，提供了更高的灵活性。框架的意图是最终从中移除表面色调颜色。

如果为 null，则使用 [SearchBarThemeData.surfaceTintColor] 的值。如果该值也为 null，则默认值为 [Colors.transparent]。

### textCapitalization

{@macro flutter.widgets.editableText.textCapitalization}

### textInputAction

{@macro material_ui.TextField.textInputAction}

### textStyle

正在编辑的文本所使用的样式。

如果为 null，默认使用当前 [Theme] 的 `bodyLarge` 文本样式，默认文本颜色为 [ColorScheme.onSurface]。

### trailing

在文本框之后以一行方式显示的组件列表。

通常这些操作可以代表其他搜索方式（例如语音搜索）、一个头像、一个独立的高层级操作（例如当前位置），或一个溢出菜单，末尾操作不应超过两个。
