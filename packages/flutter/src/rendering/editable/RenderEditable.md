---
title: RenderEditable
slug: RenderEditable-class
---

在可滚动容器中显示文本，可能带有闪烁的光标，并支持手势识别器。

这是可编辑文本字段的渲染器。它不直接提供文本编辑功能，但会处理文本选择和文本光标的操作。

[text] 会显示出来，按给定的 [offset] 滚动，并根据 [textAlign] 对齐。[maxLines] 属性控制文本是显示为一行还是多行。如果 [selection] 未折叠，则会以 [selectionColor] 绘制；如果它*已*折叠，则表示光标位置。当 [showCursor] 为 true 时会显示光标，并以 [cursorColor] 绘制。

键盘处理、输入法（IME）处理、滚动、切换 [showCursor] 值以实现光标真正闪烁，以及上面未提及的其他功能，均由上层负责，本对象不处理。

## 构造函数

### new

```dart
RenderEditable({
  InlineSpan? text,
  required TextDirection textDirection,
  TextAlign textAlign = TextAlign.start,
  Color? cursorColor,
  Color? backgroundCursorColor,
  ValueNotifier<bool>? showCursor,
  bool? hasFocus,
  required LayerLink startHandleLayerLink,
  required LayerLink endHandleLayerLink,
  int? maxLines = 1,
  int? minLines,
  bool expands = false,
  StrutStyle? strutStyle,
  Color? selectionColor,
  @Deprecated(
    'Use textScaler instead. '
    'Use of textScaleFactor was deprecated in preparation for the upcoming nonlinear text scaling support. '
    'This feature was deprecated after v3.12.0-2.0.pre.',
  )
  double textScaleFactor = 1.0,
  TextScaler textScaler = TextScaler.noScaling,
  TextSelection? selection,
  required ViewportOffset offset,
  bool ignorePointer = false,
  bool readOnly = false,
  bool forceLine = true,
  TextHeightBehavior? textHeightBehavior,
  TextWidthBasis textWidthBasis = TextWidthBasis.parent,
  String obscuringCharacter = '•',
  bool obscureText = false,
  Locale? locale,
  double cursorWidth = 1.0,
  double? cursorHeight,
  Radius? cursorRadius,
  bool paintCursorAboveText = false,
  Offset cursorOffset = Offset.zero,
  double devicePixelRatio = 1.0,
  ui.BoxHeightStyle selectionHeightStyle = ui.BoxHeightStyle.max,
  ui.BoxWidthStyle selectionWidthStyle = ui.BoxWidthStyle.max,
  bool? enableInteractiveSelection,
  EdgeInsets floatingCursorAddedMargin = const EdgeInsets.fromLTRB(
    4,
    4,
    4,
    5,
  ),
  TextRange? promptRectRange,
  Color? promptRectColor,
  Clip clipBehavior = Clip.hardEdge,
  required TextSelectionDelegate textSelectionDelegate,
  RenderEditablePainter? painter,
  RenderEditablePainter? foregroundPainter,
  List<RenderBox>? children,
})
```

创建一个渲染对象，用于实现文本字段的视觉呈现。

[textAlign] 参数默认为 [TextAlign.start]。

如果未指定 [showCursor]，则默认隐藏光标。

可以将 [maxLines] 属性设为 null 以取消行数限制。默认值为 1，表示这是单行文本字段。如果不为 null，则必须大于零。

如果不需要滚动，[offset] 可使用 [ViewportOffset.zero]。

## 实例属性

### backgroundCursorColor

无 setter
绘制浮动光标时，用于绘制随文本对齐的光标的颜色。

通常应设为 [CupertinoColors.inactiveGray]。

如果为 null，则不绘制背景光标。

另请参阅：

- [FloatingCursorDragState]，其中详细说明了浮动光标功能。

### clipBehavior

无 setter
{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.hardEdge]。

### cursorColor

无 setter
绘制光标时使用的颜色。

### cursorHeight

无 setter
光标的高度。

该值可以为 null，此时获取器实际上会返回 [preferredLineHeight]。

将其设为自身会把值固定为当前的 [preferredLineHeight]；将其设为 null 则恢复为依赖 [preferredLineHeight] 的行为。

### cursorOffset

无 setter
{@template flutter.rendering.RenderEditable.cursorOffset}
绘制屏幕上的光标时所使用的偏移量（以像素为单位）。

默认情况下，光标位置在 iOS 平台上应设为偏移 (-[cursorWidth] * 0.5, 0.0)，在 Android 平台上应设为 (0, 0)。偏移量的应用起点是默认情况下光标最终渲染出的任意位置。
{@endtemplate}

### cursorRadius

无 setter
光标圆角的圆润程度。

null 值等同于 [Radius.zero]。

### cursorWidth

无 setter
光标的粗细。

### devicePixelRatio

无 setter
当前设备的像素比。

应通过查询 MediaQuery 的 devicePixelRatio 获取。

### enableInteractiveSelection

无 setter
是否允许用户更改选区。

由于 [RenderEditable] 本身不处理选区操作，该属性实际上只影响提供给系统的无障碍提示（通过 [describeSemanticsConfiguration]）是否启用选区操作。为此对象提供选区操作功能是其所有者的责任。

此字段由 [selectionEnabled] 使用（进而控制上述无障碍提示）。当为 null 时，会改用 [obscureText] 来决定 [selectionEnabled] 的值。

### endHandleLayerLink

无 setter
选区结束手柄的 [LayerLink]。

[RenderEditable] 负责计算此 [LayerLink] 的 [Offset]，该值将作为结束手柄的 [CompositedTransformTarget] 使用。

### expands

无 setter
{@macro flutter.widgets.editableText.expands}

### floatingCursorAddedMargin

应用于文本字段的内边距，用于确定移动浮动光标时的边界。

默认使用左、上、右均为 4，下为 5 的内边距。

另请参阅：

- [FloatingCursorDragState]，其中详细说明了浮动光标功能。

### floatingCursorOn

无 setter
如果浮动光标可见则返回 true，否则返回 false。

### forceLine

无 setter
该渲染对象是否无论文本宽度如何都占满整行。

### foregroundPainter

无 setter
用于在此 [RenderEditable] 的文本内容上方绘制的 [RenderEditablePainter]。

新的 [RenderEditablePainter] 将替换先前指定的前景绘制器，如果新绘制器的 `shouldRepaint` 方法返回 true，则会安排重绘。

### hasFocus

无 setter
该可编辑对象当前是否获得焦点。

### ignorePointer

[handleEvent] 是否会将指针事件传播给选区处理程序。

如果此属性为 true，[handleEvent] 会假定此渲染器将通过 [handleTapDown]、[handleTap]、[handleDoubleTap] 和 [handleLongPress] 收到输入手势的通知。

如果文本 span 中存在任何手势识别器，[handleEvent] 仍会将指针事件传播给这些识别器。

此属性的默认值为 false。

### lastSecondaryTapDownPosition

无 setter
{@template flutter.rendering.RenderEditable.lastSecondaryTapDownPosition}
此文本输入上最近一次次要点击按下事件的位置。
{@endtemplate}

### locale

无 setter
供该渲染器内部的 [TextPainter] 用于选择特定区域设置字体。

在某些情况下，同一个 Unicode 字符在不同的区域设置下渲染方式可能不同。例如，"骨"字在中文和日文的区域设置下渲染方式不同。在这类情况下，可使用 [locale] 来选择特定区域设置的字体。

如果该值为 null，则会使用一种依赖系统的算法来选择字体。

### maxLines

无 setter
文本可跨越的最大行数，必要时会换行。

如果为 1（默认值），文本不会换行，而是无限延伸。

如果为 null，则行数没有限制。

当此值不为 null 时，该渲染对象的固有高度为一行文本的高度乘以此值。换句话说，这也控制着实际编辑组件的高度。

### maxLines

该值可以为 null。如果不为 null，则必须大于零。

### maxScrollExtent

无 setter
允许文本滚动的最大量。

此值仅在布局完成后有效，并且可能随着文本的增删而变化，以便在 [expands] 设为 true 时适应展开。

### minLines

无 setter
{@macro flutter.widgets.editableText.minLines}

### minLines

该值可以为 null。如果不为 null，则必须大于零。

### obscureText

无 setter
是否隐藏正在编辑的文本（例如用于密码）。

### obscuringCharacter

无 setter
当 [obscureText] 为 true 时，用于遮蔽文本的字符。

其长度必须恰好为一。

### offset

无 setter
绘制文本时所使用的偏移量。

如果文本内容比可编辑行本身更大，可编辑行会裁剪文本。此属性通过在裁剪前按给定偏移量移动文本，来控制文本的哪一部分可见。

### paintCursorAboveText

无 setter
{@template flutter.rendering.RenderEditable.paintCursorAboveText}
光标应绘制在文本上方还是下方。

默认情况下，在 iOS 平台上光标绘制在上方，在 Android 平台上绘制在下方。
{@endtemplate}

### painter

无 setter
用于在此 [RenderEditable] 的文本内容下方绘制的 [RenderEditablePainter]。

新的 [RenderEditablePainter] 将替换先前指定的绘制器，如果新绘制器的 `shouldRepaint` 方法返回 true，则会安排重绘。

### plainText

无 setter
返回 [TextPainter] 中文本的纯文本版本。

如果 [obscureText] 为 true，则返回被遮蔽的文本。参见 [obscureText] 和 [obscuringCharacter]。若要获取带样式的文本（以 [InlineSpan] 树的形式），请使用 [text]。

### preferredLineHeight

无 setter
文本中一行高度的估计值。参见 [TextPainter.preferredLineHeight]。这不需要更新布局。

### promptRectColor

无 setter
用于绘制提示矩形的颜色。

提示矩形仅会在非 web 的 iOS 应用中被请求。

### readOnly

无 setter
此渲染对象是否为只读。

### selection

无 setter
被选中的文本区域（如果有）。

光标位置由一个折叠的选区表示。

如果 [selection] 为 null，则表示没有选区，此时尝试操作选区将抛出异常。

### selectionColor

无 setter
绘制选区时使用的颜色。

### selectionEnabled

无 setter
是否根据 [enableInteractiveSelection] 和 [obscureText] 的值启用交互式选择。

由于 [RenderEditable] 本身不处理选区操作，该属性实际上只影响提供给系统的无障碍提示（通过 [describeSemanticsConfiguration]）是否启用选区操作。为此对象提供选区操作功能是其所有者的责任。

默认情况下，[enableInteractiveSelection] 为 null，[obscureText] 为 false，此获取器返回 true。

如果 [enableInteractiveSelection] 为 null 且 [obscureText] 为 true，则此获取器返回 false。这是密码字段的常见情形。

如果 [enableInteractiveSelection] 非 null，则返回其值。应用可将 [enableInteractiveSelection] 设为 true 以便为密码字段启用交互式选择，或设为 false 以无条件禁用交互式选择。

### selectionEndInViewport

无 setter
跟踪所选文本末尾的位置是否在视口内。

例如，如果文本内容为“Hello World”，用户选中了“World”，然后滚动到只有“Hello”可见，此值将变为“false”。如果用户滚动回去使“d”重新可见，此值将变为“true”。

此布尔值表示文本是否已滚动到使手柄位于文本字段视口内，而不是表示其是否真正在屏幕上可见。

### selectionHeightStyle

无 setter
控制选区高亮框的计算高度。

参见 [ui.BoxHeightStyle] 了解可用样式的详情。

### selectionStartInViewport

无 setter
跟踪所选文本起始位置是否在视口内。

例如，如果文本内容为“Hello World”，用户选中了“Hello”，然后滚动到只有“World”可见，此值将变为 false。如果用户滚动回去使“H”重新可见，此值将变为 true。

此布尔值表示文本是否已滚动到使手柄位于文本字段视口内，而不是表示其是否真正在屏幕上可见。

### selectionWidthStyle

无 setter
控制选区高亮框的计算宽度。

参见 [ui.BoxWidthStyle] 了解可用样式的详情。

### showCursor

无 setter
是否绘制光标。

### startHandleLayerLink

无 setter
选区起始手柄的 [LayerLink]。

[RenderEditable] 负责计算此 [LayerLink] 的 [Offset]，该值将作为起始手柄的 [CompositedTransformTarget] 使用。

### strutStyle

无 setter
渲染器内部的 [TextPainter] 用于确定所用 strut 的 [StrutStyle]。

### text

无 setter
以 [InlineSpan] 树形式表示的、要绘制的文本。

若要获取纯文本表示形式，请使用 [plainText]。

### textAlign

无 setter
文本应如何水平对齐。

### textDirection

无 setter
文本的方向性。

这决定了 [textAlign] 的 [TextAlign.start]、[TextAlign.end] 和 [TextAlign.justify] 取值应如何解释。

这也用于消除双向文本渲染方式的歧义。例如，如果 [text] 是一段英文短语后跟一段希伯来文短语，在 [TextDirection.ltr] 语境下，英文短语在左、希伯来文短语在其右侧；而在 [TextDirection.rtl] 语境下，英文短语在右、希伯来文短语在其左侧。

### textHeightBehavior

无 setter
{@macro dart.ui.textHeightBehavior}

### textScaleFactor

无 setter
已弃用。将在 Flutter 未来版本中移除。请改用 [textScaler]。

每个逻辑像素对应的字体像素数。

例如，如果文本缩放因子为 1.5，文本将比指定字号大 50%。

### textScaler

无 setter
{@macro flutter.painting.textPainter.textScaler}

### textSelectionDelegate

控制文本选区的对象，此渲染对象用它来实现剪切、复制和粘贴键盘快捷键。

它会让剪切、复制和粘贴功能与最近设置的 [TextSelectionDelegate] 配合工作。

### textWidthBasis

无 setter
{@macro flutter.painting.textPainter.textWidthBasis}

### wordBoundaries

无 setter
{@macro flutter.painting.TextPainter.wordBoundaries}

## 实例方法

### calculateBoundedFloatingCursorOffset

```dart
Offset calculateBoundedFloatingCursorOffset(
  Offset rawCursorOffset, {
  bool? shouldResetOrigin,
})
```

返回文本字段中最接近原始光标偏移量的位置。

另请参阅：

- [FloatingCursorDragState]，其中详细说明了浮动光标功能。

### getBoxesForSelection

```dart
List<TextBox> getBoxesForSelection(TextSelection selection)
```

返回一个矩形列表，用于界定给定选区的边界，以及文本方向。文本方向由引擎用于计算距给定点最近的位置。

更多详情参见 [TextPainter.getBoxesForSelection]。

### getEndpointsForSelection

```dart
List<TextSelectionPoint> getEndpointsForSelection(
  TextSelection selection,
)
```

返回给定选区端点的本地坐标。

如果选区已折叠（因此仅占据一个点），返回的列表长度为一；否则选区未折叠，返回的列表长度为二。在后一种情况下，这两个点实际上仍可能位于同一位置（例如，由于双向选区包含一些文本，但其两端在中间相遇）。

另请参阅：

- [getLocalRectForCaret]，其作用等价，但针对的是 [TextPosition] 而非 [TextSelection]。

### getLineAtOffset

```dart
TextSelection getLineAtOffset(TextPosition position)
```

重写
{@macro flutter.services.TextLayoutMetrics.getLineAtOffset}

### getLocalRectForCaret

```dart
Rect getLocalRectForCaret(TextPosition caretPosition)
```

返回给定文本位置处光标在本地坐标系中的 [Rect]。

另请参阅：

- [getPositionForPoint]，其为反向操作，接收全局坐标系中的 [Offset] 并返回 [TextPosition]。
- [getEndpointsForSelection]，其作用等价，但针对的是选区而非某个具体文本位置。
- [TextPainter.getOffsetForCaret]，[TextPainter] 对象上的等价方法。

### getPositionForPoint

```dart
TextPosition getPositionForPoint(Offset globalPosition)
```

返回给定全局坐标在文本中对应的位置。

另请参阅：

- [getLocalRectForCaret]，其为反向操作，接收 [TextPosition] 并返回 [Rect]。
- [TextPainter.getPositionForOffset]，[TextPainter] 对象上的等价方法。

### getRectForComposingRange

```dart
Rect? getRectForComposingRange(TextRange range)
```

返回本地坐标系中能覆盖指定 [TextRange] 内文本的最小 [Rect]。

此方法用于计算 iOS 上输入法（IME）状态栏的大致位置。

如果给定 `range` 的 [TextRange.isValid] 为 false，或给定的 `range` 已折叠，则返回 null。

### getTextPositionAbove

```dart
TextPosition getTextPositionAbove(TextPosition position)
```

重写
{@macro flutter.services.TextLayoutMetrics.getTextPositionAbove}

### getTextPositionBelow

```dart
TextPosition getTextPositionBelow(TextPosition position)
```

重写
{@macro flutter.services.TextLayoutMetrics.getTextPositionBelow}

### getWordAtOffset

```dart
TextSelection getWordAtOffset(TextPosition position)
```

返回一个 [TextSelection]，涵盖给定 [TextPosition] 处的单词。

### getWordBoundary

```dart
TextRange getWordBoundary(TextPosition position)
```

重写
{@macro flutter.painting.TextPainter.getWordBoundary}

### handleDoubleTap

```dart
void handleDoubleTap()
```

如果 [ignorePointer] 为 false（默认值），则内部手势识别器的 [DoubleTapGestureRecognizer.onDoubleTap] 回调会调用此方法。

当 [ignorePointer] 为 true 时，祖先组件必须通过调用此方法来响应双击事件。

### handleLongPress

```dart
void handleLongPress()
```

如果 [ignorePointer] 为 false（默认值），则内部手势识别器的 [LongPressGestureRecognizer.onLongPress] 回调会调用此方法。

当 [ignorePointer] 为 true 时，祖先组件必须通过调用此方法来响应长按事件。

### handleSecondaryTapDown

```dart
void handleSecondaryTapDown(TapDownDetails details)
```

跟踪次要点击按下事件的位置。

在根据次要点击的位置尝试更改选区之前，应先调用此方法。

### handleTap

```dart
void handleTap()
```

如果 [ignorePointer] 为 false（默认值），则内部手势识别器的 [TapGestureRecognizer.onTap] 回调会调用此方法。

当 [ignorePointer] 为 true 时，祖先组件必须通过调用此方法来响应点击事件。

### handleTapDown

```dart
void handleTapDown(TapDownDetails details)
```

如果 [ignorePointer] 为 false（默认值），则内部手势识别器的 [TapGestureRecognizer.onTapDown] 回调会调用此方法。

当 [ignorePointer] 为 true 时，祖先组件必须通过调用此方法来响应点击按下事件。

### selectPosition

```dart
void selectPosition({required SelectionChangedCause cause})
```

将选区移动到最近一次点击按下的位置。

{@template flutter.rendering.RenderEditable.selectPosition}
此方法主要用于将全局位置的用户输入转换为 [TextSelection]。当与 [EditableText] 配合使用时，选区变化会反馈到 [TextEditingController.selection]。

如果有 [TextEditingController]，通常直接以编程方式操作其 `value` 或 `selection` 会更简单。
{@endtemplate}

### selectPositionAt

```dart
void selectPositionAt({
  required Offset from,
  Offset? to,
  required SelectionChangedCause cause,
})
```

在全局位置 [from] 和 [to] 之间选择文本。

[from] 对应 [TextSelection.baseOffset]，[to] 对应 [TextSelection.extentOffset]。

### selectWord

```dart
void selectWord({required SelectionChangedCause cause})
```

选中最近一次点击按下位置周围的单词。

{@macro flutter.rendering.RenderEditable.selectPosition}

### selectWordEdge

```dart
void selectWordEdge({required SelectionChangedCause cause})
```

将选区移动到单词的开头或结尾。

{@macro flutter.rendering.RenderEditable.selectPosition}

### selectWordsInRange

```dart
void selectWordsInRange({
  required Offset from,
  Offset? to,
  required SelectionChangedCause cause,
})
```

选中与给定全局位置范围相交的一段文本中的所有单词。

被选中的单词集合并不严格受限于该全局位置范围。

选区的首尾端点始终分别位于一个单词的开头和结尾。

{@macro flutter.rendering.RenderEditable.selectPosition}

### setFloatingCursor

```dart
void setFloatingCursor(
  FloatingCursorDragState state,
  Offset boundedOffset,
  TextPosition lastTextPosition, {
  double? resetLerpValue,
})
```

设置浮动光标的屏幕位置，以及距该光标最近的文本位置。

另请参阅：

- [FloatingCursorDragState]，其中详细说明了浮动光标功能。

### setPromptRectRange

```dart
void setPromptRectRange(TextRange? newRange)
```

关闭当前显示的提示矩形，并以 [promptRectColor] 指定的颜色在 [newRange] 上显示一个新的提示矩形。

提示矩形仅会在非 web 的 iOS 应用中被请求。

设为 null 时，会关闭当前显示的提示矩形（如果有）。

### startVerticalCaretMovement

```dart
VerticalCaretMovementRun startVerticalCaretMovement(
  TextPosition startPosition,
)
```

在文本中给定位置开始一个 [VerticalCaretMovementRun]，用于处理连续的垂直光标移动。

这可用于处理输入字段中连续的向上/向下方向键移动。

{@macro flutter.rendering.RenderEditable.verticalArrowKeyMovement}

[VerticalCaretMovementRun.isValid] 属性表示文本布局是否已发生变化，从而使该垂直光标序列失效。

调用方通常应在 [VerticalCaretMovementRun.isValid] 变为 false 时，或在其他应中断该垂直光标序列的场合，丢弃该 [VerticalCaretMovementRun]。
