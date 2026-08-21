---
title: SearchAnchor
slug: SearchAnchor-class
---

管理一个"搜索视图"路由，让用户可以从搜索查询的建议补全项中进行选择。

搜索视图的路由既可以通过创建一个 [SearchController] 并调用 [SearchController.openView] 来显示，也可以通过点击锚点来显示。当锚点被点击或调用 [SearchController.openView] 时，搜索视图会增长到特定尺寸，或者增长到填满整个屏幕。默认情况下，搜索视图只在移动平台上全屏显示，可以使用 [SearchAnchor.isFullScreen] 覆盖此默认设置。

搜索视图通常由 [SearchBar]、[IconButton] 或 [Icon] 打开。如果 [builder] 返回的是一个 Icon 或任何不可点击的组件，就不必显式调用 [SearchController.openView]。

如果窗口大小发生变化且搜索视图路由不处于全屏模式，该路由会被弹出。但如果搜索视图路由处于全屏模式，改变窗口大小（例如将移动设备从纵向旋转为横向）不会关闭搜索视图。

<callout-box>

此示例展示了如何使用 IconButton 在 [SearchAnchor] 中打开一个搜索视图，同时也展示了如何使用 [SearchController] 打开或关闭搜索视图路由。

{@macro material_ui.dartpad_guide}

{@example /example/lib/search_anchor/search_anchor.2.dart#body}

</callout-box>

<callout-box>

此示例展示了如何搭配 [SearchAnchor] 作为标题，设置一个悬浮（或固定）的 AppBar。

{@macro material_ui.dartpad_guide}

{@example /example/lib/search_anchor/search_anchor.1.dart#body}

</callout-box>

<callout-box>

此示例展示了如何从远程 API 获取搜索建议。

{@macro material_ui.dartpad_guide}

{@example /example/lib/search_anchor/search_anchor.3.dart#body}

</callout-box>

<callout-box>

此示例展示了如何异步获取搜索建议，并对网络调用进行防抖处理。

{@macro material_ui.dartpad_guide}

{@example /example/lib/search_anchor/search_anchor.4.dart#body}

</callout-box>

另请参阅：

- [SearchBar]，定义搜索栏的组件。
- [SearchBarTheme]，覆盖搜索栏默认配置的组件。
- [SearchViewTheme]，覆盖搜索视图默认配置的组件。

## 构造函数

### new

```dart
const SearchAnchor({
  super.key,
  bool? isFullScreen,
  SearchController? searchController,
  ViewBuilder? viewBuilder,
  Widget? viewLeading,
  Iterable<Widget>? viewTrailing,
  String? viewHintText,
  Color? viewBackgroundColor,
  double? viewElevation,
  Color? viewSurfaceTintColor,
  BorderSide? viewSide,
  OutlinedBorder? viewShape,
  EdgeInsetsGeometry? viewBarPadding,
  double? headerHeight,
  TextStyle? headerTextStyle,
  TextStyle? headerHintStyle,
  Color? dividerColor,
  BoxConstraints? viewConstraints,
  EdgeInsetsGeometry? viewPadding,
  bool? shrinkWrap,
  TextCapitalization? textCapitalization,
  ValueChanged<String>? viewOnChanged,
  ValueChanged<String>? viewOnSubmitted,
  VoidCallback? viewOnClose,
  VoidCallback? viewOnOpen,
  required SearchAnchorChildBuilder builder,
  required SuggestionsBuilder suggestionsBuilder,
  TextInputAction? textInputAction,
  TextInputType? keyboardType,
  bool enabled = true,
  SmartDashesType? smartDashesType,
  SmartQuotesType? smartQuotesType,
})
```

创建一个 const [SearchAnchor]。

[builder] 和 [suggestionsBuilder] 参数是必需的。

### bar

```dart
SearchAnchor.bar({
  Widget? barLeading,
  Iterable<Widget>? barTrailing,
  String? barHintText,
  GestureTapCallback? onTap,
  ValueChanged<String>? onSubmitted,
  ValueChanged<String>? onChanged,
  VoidCallback? onClose,
  VoidCallback? onOpen,
  WidgetStateProperty<double?>? barElevation,
  WidgetStateProperty<Color?>? barBackgroundColor,
  WidgetStateProperty<Color?>? barOverlayColor,
  WidgetStateProperty<BorderSide?>? barSide,
  WidgetStateProperty<OutlinedBorder?>? barShape,
  WidgetStateProperty<EdgeInsetsGeometry?>? barPadding,
  EdgeInsetsGeometry? viewBarPadding,
  WidgetStateProperty<TextStyle?>? barTextStyle,
  WidgetStateProperty<TextStyle?>? barHintStyle,
  ViewBuilder? viewBuilder,
  Widget? viewLeading,
  Iterable<Widget>? viewTrailing,
  String? viewHintText,
  Color? viewBackgroundColor,
  double? viewElevation,
  BorderSide? viewSide,
  OutlinedBorder? viewShape,
  double? viewHeaderHeight,
  TextStyle? viewHeaderTextStyle,
  TextStyle? viewHeaderHintStyle,
  Color? dividerColor,
  BoxConstraints? constraints,
  BoxConstraints? viewConstraints,
  EdgeInsetsGeometry? viewPadding,
  bool? shrinkWrap,
  bool? isFullScreen,
  SearchController searchController,
  TextCapitalization textCapitalization,
  required SuggestionsBuilder suggestionsBuilder,
  TextInputAction? textInputAction,
  TextInputType? keyboardType,
  EdgeInsets scrollPadding,
  EditableTextContextMenuBuilder contextMenuBuilder,
  bool enabled,
  SmartDashesType? smartDashesType,
  SmartQuotesType? smartQuotesType,
})
```

创建一个带有 [SearchBar] 的 [SearchAnchor]，点击该 [SearchBar] 会打开搜索视图。

所有 barX 参数用于自定义锚点，与之类似，所有 viewX 参数用于覆盖视图的默认值。

<callout-box>

此示例展示了如何使用 [SearchAnchor.bar]（它使用一个默认的搜索栏）打开搜索视图路由。

{@macro material_ui.dartpad_guide}

{@example /example/lib/search_anchor/search_anchor.0.dart#body}

</callout-box>

## 实例属性

### builder

调用以创建一个组件，点击该组件会打开搜索视图路由。

此构建器返回的组件在被点击时会淡出，同时搜索视图路由会淡入。

### dividerColor

搜索视图上分隔线的颜色。

如果此属性为 null，则使用 [SearchViewThemeData.dividerColor]。如果该值也为 null，则默认值为 [ColorScheme.outline]。

### enabled

此组件当前是否可交互。

为 false 时，此组件会忽略点击操作并显示为变暗状态。

默认值为 true。

### headerHeight

搜索视图上搜索框的高度。

如果为 null，则使用 [SearchViewThemeData.headerHeight] 的值。如果该值也为 null，默认值为 56.0。

### headerHintStyle

搜索视图上 [viewHintText] 使用的样式。

如果为 null，则使用 [SearchViewThemeData.headerHintStyle] 的值。如果该值也为 null，则使用 [headerTextStyle] 的值。如果该值也为 null，默认使用当前 [Theme] 的 `bodyLarge` 文本样式，默认文本颜色为 [ColorScheme.onSurfaceVariant]。

### headerTextStyle

搜索视图上正在编辑的文本所使用的样式。

如果为 null，默认使用当前 [Theme] 的 `bodyLarge` 文本样式，默认文本颜色为 [ColorScheme.onSurface]。

### isFullScreen

点击 [SearchAnchor] 时，搜索视图是否会增长到填满整个屏幕。

默认情况下，搜索视图在移动设备上是全屏的。在其他平台上，搜索视图只会增长到由锚点和默认尺寸决定的特定大小。

### keyboardType

键盘所使用的操作按钮类型。

默认为 [TextField] 中指定的默认值。

### searchController

一个可选的控制器，允许从其他组件打开或关闭搜索视图。

如果为 null，则会自动创建一个内部搜索控制器，用于在用户点击锚点时打开搜索视图。

### shrinkWrap

搜索视图是否应根据其内容收缩包裹。

如果搜索视图是全屏的，则此设置不起作用。

如果为 null，则使用 [SearchViewThemeData.shrinkWrap] 的值。如果该值也为 null，则默认值为 `false`。

### smartDashesType

配置此 [SearchAnchor] 所使用的文本框如何处理智能短划线。

例如，启用后，双连字符（`--`）在 iOS 上可能会自动替换为长破折号（`—`）。

默认值为 [SmartDashesType.enabled]。

另请参阅：

- [TextField.smartDashesType]，在独立的 [TextField] 上提供相同的配置选项。

### smartQuotesType

配置此 [SearchAnchor] 所使用的文本框如何处理智能引号。

例如，启用后，直引号（`"`）在 iOS 上可能会自动替换为弯引号（`“ ”`）。

默认值为 [SmartQuotesType.enabled]。

另请参阅：

- [TextField.smartQuotesType]，在独立的 [TextField] 上提供相同的配置选项。

### suggestionsBuilder

调用以获取搜索视图的建议列表。

此构建器在搜索视图首次显示时调用一次，此后每当搜索文本发生变化时都会再次调用。

默认情况下，此构建器返回的列表会布局在一个 [ListView] 中。要使用不同的布局，可以通过 [viewBuilder] 进行覆盖。

### textCapitalization

{@macro flutter.widgets.editableText.textCapitalization}

### textInputAction

{@macro material_ui.TextField.textInputAction}

### viewBackgroundColor

搜索视图的背景填充颜色。

如果为 null，则使用 [SearchViewThemeData.backgroundColor] 的值。如果该值也为 null，则默认值为 [ColorScheme.surfaceContainerHigh]。

### viewBarPadding

搜索视图的搜索栏所使用的内边距。

如果为 null，则默认水平方向为 8.0。

### viewBuilder

可选回调，用于获取布局搜索视图建议列表的组件。

默认视图使用垂直滚动方向的 [ListView]。

### viewConstraints

搜索视图的可选尺寸约束。

默认情况下，搜索视图的宽度与锚点相同，高度为屏幕的 2/3。如果视图的宽度和高度都在 [viewConstraints] 范围内，视图会显示其默认尺寸；否则，视图的尺寸会受此属性约束。

如果为 null，则使用 [SearchViewThemeData.constraints] 的值。如果该值也为 null，则约束默认为：

```dart
const BoxConstraints(minWidth: 360.0, minHeight: 240.0)
```

### viewElevation

搜索视图的 [Material] 的层级高度。

如果为 null，则使用 [SearchViewThemeData.elevation] 的值。如果该值也为 null，默认值为 6.0。

### viewHintText

当搜索栏的输入框为空时显示的文本。

### viewLeading

搜索视图打开时，显示在文本输入框之前的可选组件。

通常 [viewLeading] 组件是一个 [Icon] 或 [IconButton]。

默认值为一个用于弹出视图的返回按钮。

### viewOnChanged

每当用户修改搜索视图的文本框时调用。

另请参阅：

- [viewOnSubmitted]，在用户表示已完成搜索视图文本框的编辑时调用。

### viewOnClose

搜索视图关闭时调用。

### viewOnOpen

搜索视图打开时调用。

### viewOnSubmitted

当用户表示已完成搜索视图文本框中文本的编辑时调用。通常在用户按下回车键时调用。

另请参阅：

- [viewOnChanged]，在用户修改搜索视图的文本框时调用。

### viewPadding

搜索视图所使用的内边距。

如果搜索视图是全屏的，则此设置不起作用。

如果为 null，则使用 [SearchViewThemeData.padding] 的值。

### viewShape

搜索视图底层 [Material] 的形状。

此形状与 [viewSide] 结合，构成带有轮廓线的形状。

如果为 null，则使用 [SearchViewThemeData.shape] 的值。如果该值也为 null，则全屏模式下默认值为矩形形状，其他情况下默认值为半径为 28.0 的 [RoundedRectangleBorder] 形状。

### viewSide

搜索视图轮廓线的颜色和粗细。

此值与 [viewShape] 结合，构成带有轮廓线的形状。如果视图是全屏的，此设置会被忽略。

如果为 null，则使用 [SearchViewThemeData.side] 的值。如果该值也为 null，搜索视图默认没有轮廓线。

### viewSurfaceTintColor

搜索视图 [Material] 的表面色调颜色。

不建议使用此属性。[Material 3 规范](https://m3.material.io/styles/color/the-color-system/color-roles) 在其 [ColorScheme] 中引入了一套基于色调的 surface 和 surface container，提供了更高的灵活性。框架的意图是最终从中移除表面色调颜色。

如果为 null，则使用 [SearchViewThemeData.surfaceTintColor] 的值。如果该值也为 null，则默认值为 [ColorScheme.surfaceTint]。

### viewTrailing

搜索视图打开时，显示在文本输入框之后的可选组件列表。

通常 [viewTrailing] 组件列表只有一到两个组件。

默认值为一个用于清空输入框文本的图标按钮。
