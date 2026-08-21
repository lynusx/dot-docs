---
title: SelectableText
slug: SelectableText-class
---

一段可选中的文本，具有单一样式。

请考虑改用 [SelectionArea] 或 [SelectableRegion]，它们可在整个组件子树（不仅限于 [Text] 组件）上启用文本选择。

[SelectableText] 组件以单一样式显示一串文本。根据布局约束的不同，该字符串可能会跨多行显示，也可能全部显示在同一行上。

可在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=ZSU3ZXOs6hc)了解 [SelectableText] 的更多信息。

[style] 参数是可选的。如果省略该参数，文本会使用最近的外层 [DefaultTextStyle] 的样式。如果给定样式的 [TextStyle.inherit] 属性为 true（默认值），则给定样式会与最近的外层 [DefaultTextStyle] 合并。这种合并行为很有用，例如可以在使用默认字体系列和大小的同时使文本加粗。

{@macro cupertino_ui.textfield.wantKeepAlive}

<callout-box>

```dart
const SelectableText(
  'Hello! How are you?',
  textAlign: TextAlign.center,
  style: TextStyle(fontWeight: FontWeight.bold),
)
```

</callout-box>

使用 [SelectableText.rich] 构造函数，[SelectableText] 组件可以显示一段带有不同样式 [TextSpan] 的文字。以下示例以不同样式显示"Hello beautiful world"中的每个单词。

<callout-box>

```dart
const SelectableText.rich(
  TextSpan(
    text: 'Hello', // default text style
    children: <TextSpan>[
      TextSpan(text: ' beautiful ', style: TextStyle(fontStyle: FontStyle.italic)),
      TextSpan(text: 'world', style: TextStyle(fontWeight: FontWeight.bold)),
    ],
  ),
)
```

</callout-box>

## 交互性

要让 [SelectableText] 响应触摸事件，可使用 [onTap] 回调来实现所需的行为。

## 滚动注意事项

如果此 [SelectableText] 不是 [Scaffold] 的后代，且在一个 [Scrollable] 或嵌套的 [Scrollable] 中使用，请考虑在包含此 [SelectableText] 的根 [Scrollable] 之上放置一个 [ScrollNotificationObserver]，以确保 [SelectableText] 及其 [TextSelectionOverlay] 等组件之间正确协调滚动。

另请参阅：

- [Text]，此组件的不可选中版本。
- [TextField]，此组件的可编辑版本。
- [SelectionArea]，可为多个 [Text] 组件及其他组件启用选择功能。

## 构造函数

### new

```dart
const SelectableText(
  String? data, {
  super.key,
  FocusNode? focusNode,
  TextStyle? style,
  StrutStyle? strutStyle,
  TextAlign? textAlign,
  TextDirection? textDirection,
  double? textScaleFactor,
  TextScaler? textScaler,
  bool showCursor = false,
  bool autofocus = false,
  ToolbarOptions? toolbarOptions,
  int? minLines,
  int? maxLines,
  double cursorWidth = 2.0,
  double? cursorHeight,
  Radius? cursorRadius,
  Color? cursorColor,
  Color? selectionColor,
  ui.BoxHeightStyle? selectionHeightStyle,
  ui.BoxWidthStyle? selectionWidthStyle,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  bool enableInteractiveSelection = true,
  TextSelectionControls? selectionControls,
  GestureTapCallback? onTap,
  ScrollPhysics? scrollPhysics,
  ScrollBehavior? scrollBehavior,
  String? semanticsLabel,
  TextHeightBehavior? textHeightBehavior,
  TextWidthBasis? textWidthBasis,
  SelectionChangedCallback? onSelectionChanged,
  EditableTextContextMenuBuilder? contextMenuBuilder =
      _defaultContextMenuBuilder,
  TextMagnifierConfiguration? magnifierConfiguration,
})
```

创建一个可选中文本组件。

如果 [style] 参数为空，文本会使用最近的外层 [DefaultTextStyle] 的样式。

如果指定了 [showCursor]、[autofocus]、[dragStartBehavior]、[selectionHeightStyle]、[selectionWidthStyle] 和 [data] 参数，则 [maxLines] 参数必须大于 0。

### rich

```dart
const SelectableText.rich(
  TextSpan? textSpan, {
  super.key,
  FocusNode? focusNode,
  TextStyle? style,
  StrutStyle? strutStyle,
  TextAlign? textAlign,
  TextDirection? textDirection,
  double? textScaleFactor,
  TextScaler? textScaler,
  bool showCursor = false,
  bool autofocus = false,
  ToolbarOptions? toolbarOptions,
  int? minLines,
  int? maxLines,
  double cursorWidth = 2.0,
  double? cursorHeight,
  Radius? cursorRadius,
  Color? cursorColor,
  Color? selectionColor,
  ui.BoxHeightStyle? selectionHeightStyle,
  ui.BoxWidthStyle? selectionWidthStyle,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  bool enableInteractiveSelection = true,
  TextSelectionControls? selectionControls,
  GestureTapCallback? onTap,
  ScrollPhysics? scrollPhysics,
  ScrollBehavior? scrollBehavior,
  String? semanticsLabel,
  TextHeightBehavior? textHeightBehavior,
  TextWidthBasis? textWidthBasis,
  SelectionChangedCallback? onSelectionChanged,
  EditableTextContextMenuBuilder? contextMenuBuilder =
      _defaultContextMenuBuilder,
  TextMagnifierConfiguration? magnifierConfiguration,
})
```

使用 [TextSpan] 创建一个可选中文本组件。

[textSpan] 参数的 [TextSpan.children] 属性只能包含 [TextSpan]，不允许使用其他类型的 [InlineSpan]。

## 实例属性

### autofocus

{@macro flutter.widgets.editableText.autofocus}

### contextMenuBuilder

{@macro flutter.widgets.EditableText.contextMenuBuilder}

### cursorColor

光标的颜色。

光标表示当前文本的插入点。

如果为空，则使用 [DefaultSelectionStyle.cursorColor]。如果该值也为空，且 [ThemeData.platform] 为 [TargetPlatform.iOS] 或 [TargetPlatform.macOS]，则使用 [CupertinoThemeData.primaryColor]。否则使用 [ThemeData.colorScheme] 的 [ColorScheme.primary]。

### cursorHeight

{@macro flutter.widgets.editableText.cursorHeight}

### cursorRadius

{@macro flutter.widgets.editableText.cursorRadius}

### cursorWidth

{@macro flutter.widgets.editableText.cursorWidth}

### data

要显示的文本。

如果改为提供了 [textSpan]，则此属性为空。

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### enableInteractiveSelection

{@macro flutter.widgets.editableText.enableInteractiveSelection}

### focusNode

定义此组件的焦点。

只有在组件获得焦点时，文本才可被选中。

[focusNode] 是一个长期存在的对象，通常由 [StatefulWidget] 父组件管理。更多信息请参阅 [FocusNode]。

要将焦点赋予此组件，请提供一个 [focusNode]，然后使用当前的 [FocusScope] 请求焦点：

```dart
FocusScope.of(context).requestFocus(myFocusNode);
```

当组件被点击时，会自动发生此过程。

要在组件获得或失去焦点时收到通知，请向 [focusNode] 添加一个监听器：

```dart
myFocusNode.addListener(() { print(myFocusNode.hasFocus); });
```

如果为空，此组件会创建自己的 [FocusNode]，并将 [FocusNode.skipTraversal] 参数设置为 `true`，这会使该组件在焦点遍历时被跳过。

### magnifierConfiguration

文本被选中时使用的放大镜配置。

默认情况下，会在 iOS 上构建一个 [CupertinoTextMagnifier]，在 Android 上构建一个 [TextMagnifier]，在所有其他平台上则不构建任何内容。要禁止显示放大镜，可考虑传入 [TextMagnifierConfiguration.disabled]。

{@macro flutter.widgets.magnifier.intro}

### maxLines

{@macro flutter.widgets.editableText.maxLines}

### minLines

{@macro flutter.widgets.editableText.minLines}

### onSelectionChanged

{@macro flutter.widgets.editableText.onSelectionChanged}

### onTap

用户点击此可选中文本时调用。

可选中文本会构建一个 [GestureDetector]，用于处理点击等输入事件，以触发焦点请求、移动插入符号、调整选区等。用另一个 GestureDetector 包裹可选中文本来处理其中某些事件，会与内部手势检测器产生冲突，因此存在问题。

要无条件地处理点击事件，同时不干扰可选中文本内部的手势检测器，请提供此回调。

要在文本框获得或失去焦点时收到通知，请提供一个 [focusNode] 并为其添加监听器。

要在不与可选中文本内部手势检测器竞争的情况下监听任意指针事件，请使用 [Listener]。

### scrollBehavior

{@macro flutter.widgets.editableText.scrollBehavior}

### scrollPhysics

{@macro flutter.widgets.editableText.scrollPhysics}

### selectionColor

绘制选区时使用的颜色。

如果此属性为空，该组件会从继承的 [DefaultSelectionStyle]（如果存在）中获取选区颜色；如果不存在，则选区颜色在 Apple 平台上派生自 [CupertinoThemeData.primaryColor]，在其他平台上派生自 [ThemeData.colorScheme] 的 [ColorScheme.primary]。

### selectionControls

{@macro flutter.widgets.editableText.selectionControls}

### selectionEnabled

no setter
{@macro flutter.widgets.editableText.selectionEnabled}

### selectionHeightStyle

控制选区高亮框的计算高度。

有关可用样式的详情，请参阅 [ui.BoxHeightStyle]。

### selectionWidthStyle

控制选区高亮框的计算宽度。

有关可用样式的详情，请参阅 [ui.BoxWidthStyle]。

### semanticsLabel

{@macro flutter.widgets.Text.semanticsLabel}

### showCursor

{@macro flutter.widgets.editableText.showCursor}

### strutStyle

{@macro flutter.widgets.editableText.strutStyle}

### style

用于文本的样式。

如果为空，则默认为上下文的 [DefaultTextStyle]。

### textAlign

{@macro flutter.widgets.editableText.textAlign}

### textDirection

{@macro flutter.widgets.editableText.textDirection}

### textHeightBehavior

{@macro dart.ui.textHeightBehavior}

### textScaleFactor

{@macro flutter.widgets.editableText.textScaleFactor}

### textScaler

{@macro flutter.painting.textPainter.textScaler}

### textSpan

要以 [TextSpan] 形式显示的文本。

如果改为提供了 [data]，则此属性为空。

### textWidthBasis

{@macro flutter.painting.textPainter.textWidthBasis}

### toolbarOptions

工具栏选项的配置。

无论如何，粘贴和剪切都会被禁用。

如果未设置，则默认启用全选和复制。
