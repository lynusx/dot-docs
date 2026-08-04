---
title: RenderEditable
slug: RenderEditable-class
---

Displays some text in a scrollable container with a potentially blinking cursor and with gesture recognizers.

This is the renderer for an editable text field. It does not directly provide affordances for editing the text, but it does handle text selection and manipulation of the text cursor.

The [text] is displayed, scrolled by the given [offset], aligned according to [textAlign]. The [maxLines] property controls whether the text displays on one line or many. The [selection], if it is not collapsed, is painted in the [selectionColor]. If it _is_ collapsed, then it represents the cursor position. The cursor is shown while [showCursor] is true. It is painted in the [cursorColor].

Keyboard handling, IME handling, scrolling, toggling the [showCursor] value to actually blink the cursor, and other features not mentioned above are the responsibility of higher layers and not handled by this object.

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

Creates a render object that implements the visual aspects of a text field.

The [textAlign] argument defaults to [TextAlign.start].

If [showCursor] is not specified, then it defaults to hiding the cursor.

The [maxLines] property can be set to null to remove the restriction on the number of lines. By default, it is 1, meaning this is a single-line text field. If it is not null, it must be greater than zero.

Use [ViewportOffset.zero] for the [offset] if there is no need for scrolling.

## 实例属性

### backgroundCursorColor
no setter
The color to use when painting the cursor aligned to the text while rendering the floating cursor.

Typically this would be set to [CupertinoColors.inactiveGray].

If this is null, the background cursor is not painted.

See also:

- [FloatingCursorDragState], which explains the floating cursor feature in detail.

### clipBehavior
no setter
{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.hardEdge].

### cursorColor
no setter
The color to use when painting the cursor.

### cursorHeight
no setter
How tall the cursor will be.

This can be null, in which case the getter will actually return [preferredLineHeight].

Setting this to itself fixes the value to the current [preferredLineHeight]. Setting this to null returns the behavior of deferring to [preferredLineHeight].

### cursorOffset
no setter
{@template flutter.rendering.RenderEditable.cursorOffset}
The offset that is used, in pixels, when painting the cursor on screen.

By default, the cursor position should be set to an offset of (-[cursorWidth] * 0.5, 0.0) on iOS platforms and (0, 0) on Android platforms. The origin from where the offset is applied to is the arbitrary location where the cursor ends up being rendered from by default.
{@endtemplate}

### cursorRadius
no setter
How rounded the corners of the cursor should be.

A null value is the same as [Radius.zero].

### cursorWidth
no setter
How thick the cursor will be.

### devicePixelRatio
no setter
The pixel ratio of the current device.

Should be obtained by querying MediaQuery for the devicePixelRatio.

### enableInteractiveSelection
no setter
Whether to allow the user to change the selection.

Since [RenderEditable] does not handle selection manipulation itself, this actually only affects whether the accessibility hints provided to the system (via [describeSemanticsConfiguration]) will enable selection manipulation. It's the responsibility of this object's owner to provide selection manipulation affordances.

This field is used by [selectionEnabled] (which then controls the accessibility hints mentioned above). When null, [obscureText] is used to determine the value of [selectionEnabled] instead.

### endHandleLayerLink
no setter
The [LayerLink] of end selection handle.

[RenderEditable] is responsible for calculating the [Offset] of this [LayerLink], which will be used as [CompositedTransformTarget] of end handle.

### expands
no setter
{@macro flutter.widgets.editableText.expands}

### floatingCursorAddedMargin
The padding applied to text field. Used to determine the bounds when moving the floating cursor.

Defaults to a padding with left, top and right set to 4, bottom to 5.

See also:

- [FloatingCursorDragState], which explains the floating cursor feature in detail.

### floatingCursorOn
no setter
Returns true if the floating cursor is visible, false otherwise.

### forceLine
no setter
Whether this rendering object will take a full line regardless the text width.

### foregroundPainter
no setter
The [RenderEditablePainter] to use for painting above this [RenderEditable]'s text content.

The new [RenderEditablePainter] will replace the previously specified foreground painter, and schedule a repaint if the new painter's `shouldRepaint` method returns true.

### hasFocus
no setter
Whether the editable is currently focused.

### ignorePointer
Whether the [handleEvent] will propagate pointer events to selection handlers.

If this property is true, the [handleEvent] assumes that this renderer will be notified of input gestures via [handleTapDown], [handleTap], [handleDoubleTap], and [handleLongPress].

If there are any gesture recognizers in the text span, the [handleEvent] will still propagate pointer events to those recognizers.

The default value of this property is false.

### lastSecondaryTapDownPosition
no setter
{@template flutter.rendering.RenderEditable.lastSecondaryTapDownPosition}
The position of the most recent secondary tap down event on this text input.
{@endtemplate}

### locale
no setter
Used by this renderer's internal [TextPainter] to select a locale-specific font.

In some cases the same Unicode character may be rendered differently depending on the locale. For example the '骨' character is rendered differently in the Chinese and Japanese locales. In these cases the [locale] may be used to select a locale-specific font.

If this value is null, a system-dependent algorithm is used to select the font.

### maxLines
no setter
The maximum number of lines for the text to span, wrapping if necessary.

If this is 1 (the default), the text will not wrap, but will extend indefinitely instead.

If this is null, there is no limit to the number of lines.

When this is not null, the intrinsic height of the render object is the height of one line of text multiplied by this value. In other words, this also controls the height of the actual editing widget.

### maxLines
The value may be null. If it is not null, then it must be greater than zero.

### maxScrollExtent
no setter
The maximum amount the text is allowed to scroll.

This value is only valid after layout and can change as additional text is entered or removed in order to accommodate expanding when [expands] is set to true.

### minLines
no setter
{@macro flutter.widgets.editableText.minLines}

### minLines
The value may be null. If it is not null, then it must be greater than zero.

### obscureText
no setter
Whether to hide the text being edited (e.g., for passwords).

### obscuringCharacter
no setter
Character used for obscuring text if [obscureText] is true.

Must have a length of exactly one.

### offset
no setter
The offset at which the text should be painted.

If the text content is larger than the editable line itself, the editable line clips the text. This property controls which part of the text is visible by shifting the text by the given offset before clipping.

### paintCursorAboveText
no setter
{@template flutter.rendering.RenderEditable.paintCursorAboveText}
If the cursor should be painted on top of the text or underneath it.

By default, the cursor should be painted on top for iOS platforms and underneath for Android platforms.
{@endtemplate}

### painter
no setter
Sets the [RenderEditablePainter] to use for painting beneath this [RenderEditable]'s text content.

The new [RenderEditablePainter] will replace the previously specified painter, and schedule a repaint if the new painter's `shouldRepaint` method returns true.

### plainText
no setter
Returns a plain text version of the text in [TextPainter].

If [obscureText] is true, returns the obscured text. See [obscureText] and [obscuringCharacter]. In order to get the styled text as an [InlineSpan] tree, use [text].

### preferredLineHeight
no setter
An estimate of the height of a line in the text. See [TextPainter.preferredLineHeight]. This does not require the layout to be updated.

### promptRectColor
no setter
The color used to paint the prompt rectangle.

The prompt rectangle will only be requested on non-web iOS applications.

### readOnly
no setter
Whether this rendering object is read only.

### selection
no setter
The region of text that is selected, if any.

The caret position is represented by a collapsed selection.

If [selection] is null, there is no selection and attempts to manipulate the selection will throw.

### selectionColor
no setter
The color to use when painting the selection.

### selectionEnabled
no setter
Whether interactive selection are enabled based on the values of [enableInteractiveSelection] and [obscureText].

Since [RenderEditable] does not handle selection manipulation itself, this actually only affects whether the accessibility hints provided to the system (via [describeSemanticsConfiguration]) will enable selection manipulation. It's the responsibility of this object's owner to provide selection manipulation affordances.

By default, [enableInteractiveSelection] is null, [obscureText] is false, and this getter returns true.

If [enableInteractiveSelection] is null and [obscureText] is true, then this getter returns false. This is the common case for password fields.

If [enableInteractiveSelection] is non-null then its value is returned. An application might [enableInteractiveSelection] to true to enable interactive selection for a password field, or to false to unconditionally disable interactive selection.

### selectionEndInViewport
no setter
Track whether position of the end of the selected text is within the viewport.

For example, if the text contains "Hello World", and the user selects "World", then scrolls so only "Hello" is visible, this will become 'false'. If the user scrolls back so that the "d" is visible again, this will become 'true'.

This bool indicates whether the text is scrolled so that the handle is inside the text field viewport, as opposed to whether it is actually visible on the screen.

### selectionHeightStyle
no setter
Controls how tall the selection highlight boxes are computed to be.

See [ui.BoxHeightStyle] for details on available styles.

### selectionStartInViewport
no setter
Track whether position of the start of the selected text is within the viewport.

For example, if the text contains "Hello World", and the user selects "Hello", then scrolls so only "World" is visible, this will become false. If the user scrolls back so that the "H" is visible again, this will become true.

This bool indicates whether the text is scrolled so that the handle is inside the text field viewport, as opposed to whether it is actually visible on the screen.

### selectionWidthStyle
no setter
Controls how wide the selection highlight boxes are computed to be.

See [ui.BoxWidthStyle] for details on available styles.

### showCursor
no setter
Whether to paint the cursor.

### startHandleLayerLink
no setter
The [LayerLink] of start selection handle.

[RenderEditable] is responsible for calculating the [Offset] of this [LayerLink], which will be used as [CompositedTransformTarget] of start handle.

### strutStyle
no setter
The [StrutStyle] used by the renderer's internal [TextPainter] to determine the strut to use.

### text
no setter
The text to paint in the form of a tree of [InlineSpan]s.

In order to get the plain text representation, use [plainText].

### textAlign
no setter
How the text should be aligned horizontally.

### textDirection
no setter
The directionality of the text.

This decides how the [TextAlign.start], [TextAlign.end], and [TextAlign.justify] values of [textAlign] are interpreted.

This is also used to disambiguate how to render bidirectional text. For example, if the [text] is an English phrase followed by a Hebrew phrase, in a [TextDirection.ltr] context the English phrase will be on the left and the Hebrew phrase to its right, while in a [TextDirection.rtl] context, the English phrase will be on the right and the Hebrew phrase on its left.

### textHeightBehavior
no setter
{@macro dart.ui.textHeightBehavior}

### textScaleFactor
no setter
Deprecated. Will be removed in a future version of Flutter. Use [textScaler] instead.

The number of font pixels for each logical pixel.

For example, if the text scale factor is 1.5, text will be 50% larger than the specified font size.

### textScaler
no setter
{@macro flutter.painting.textPainter.textScaler}

### textSelectionDelegate
The object that controls the text selection, used by this render object for implementing cut, copy, and paste keyboard shortcuts.

It will make cut, copy and paste functionality work with the most recently set [TextSelectionDelegate].

### textWidthBasis
no setter
{@macro flutter.painting.textPainter.textWidthBasis}

### wordBoundaries
no setter
{@macro flutter.painting.TextPainter.wordBoundaries}

## 实例方法

### calculateBoundedFloatingCursorOffset

```dart
Offset calculateBoundedFloatingCursorOffset(
  Offset rawCursorOffset, {
  bool? shouldResetOrigin,
})
```

Returns the position within the text field closest to the raw cursor offset.

See also:

- [FloatingCursorDragState], which explains the floating cursor feature in detail.

### getBoxesForSelection

```dart
List<TextBox> getBoxesForSelection(TextSelection selection)
```

Returns a list of rects that bound the given selection, and the text direction. The text direction is used by the engine to calculate the closest position to a given point.

See [TextPainter.getBoxesForSelection] for more details.

### getEndpointsForSelection

```dart
List<TextSelectionPoint> getEndpointsForSelection(
  TextSelection selection,
)
```

Returns the local coordinates of the endpoints of the given selection.

If the selection is collapsed (and therefore occupies a single point), the returned list is of length one. Otherwise, the selection is not collapsed and the returned list is of length two. In this case, however, the two points might actually be co-located (e.g., because of a bidirectional selection that contains some text but whose ends meet in the middle).

See also:

- [getLocalRectForCaret], which is the equivalent but for a [TextPosition] rather than a [TextSelection].

### getLineAtOffset

```dart
TextSelection getLineAtOffset(TextPosition position)
```

override
{@macro flutter.services.TextLayoutMetrics.getLineAtOffset}

### getLocalRectForCaret

```dart
Rect getLocalRectForCaret(TextPosition caretPosition)
```

Returns the [Rect] in local coordinates for the caret at the given text position.

See also:

- [getPositionForPoint], which is the reverse operation, taking an [Offset] in global coordinates and returning a [TextPosition].
- [getEndpointsForSelection], which is the equivalent but for a selection rather than a particular text position.
- [TextPainter.getOffsetForCaret], the equivalent method for a [TextPainter] object.

### getPositionForPoint

```dart
TextPosition getPositionForPoint(Offset globalPosition)
```

Returns the position in the text for the given global coordinate.

See also:

- [getLocalRectForCaret], which is the reverse operation, taking a [TextPosition] and returning a [Rect].
- [TextPainter.getPositionForOffset], which is the equivalent method for a [TextPainter] object.

### getRectForComposingRange

```dart
Rect? getRectForComposingRange(TextRange range)
```

Returns the smallest [Rect], in the local coordinate system, that covers the text within the [TextRange] specified.

This method is used to calculate the approximate position of the IME bar on iOS.

Returns null if [TextRange.isValid] is false for the given `range`, or the given `range` is collapsed.

### getTextPositionAbove

```dart
TextPosition getTextPositionAbove(TextPosition position)
```

override
{@macro flutter.services.TextLayoutMetrics.getTextPositionAbove}

### getTextPositionBelow

```dart
TextPosition getTextPositionBelow(TextPosition position)
```

override
{@macro flutter.services.TextLayoutMetrics.getTextPositionBelow}

### getWordAtOffset

```dart
TextSelection getWordAtOffset(TextPosition position)
```

Returns a [TextSelection] that encompasses the word at the given [TextPosition].

### getWordBoundary

```dart
TextRange getWordBoundary(TextPosition position)
```

override
{@macro flutter.painting.TextPainter.getWordBoundary}

### handleDoubleTap

```dart
void handleDoubleTap()
```

If [ignorePointer] is false (the default) then this method is called by the internal gesture recognizer's [DoubleTapGestureRecognizer.onDoubleTap] callback.

When [ignorePointer] is true, an ancestor widget must respond to double tap events by calling this method.

### handleLongPress

```dart
void handleLongPress()
```

If [ignorePointer] is false (the default) then this method is called by the internal gesture recognizer's [LongPressGestureRecognizer.onLongPress] callback.

When [ignorePointer] is true, an ancestor widget must respond to long press events by calling this method.

### handleSecondaryTapDown

```dart
void handleSecondaryTapDown(TapDownDetails details)
```

Tracks the position of a secondary tap event.

Should be called before attempting to change the selection based on the position of a secondary tap.

### handleTap

```dart
void handleTap()
```

If [ignorePointer] is false (the default) then this method is called by the internal gesture recognizer's [TapGestureRecognizer.onTap] callback.

When [ignorePointer] is true, an ancestor widget must respond to tap events by calling this method.

### handleTapDown

```dart
void handleTapDown(TapDownDetails details)
```

If [ignorePointer] is false (the default) then this method is called by the internal gesture recognizer's [TapGestureRecognizer.onTapDown] callback.

When [ignorePointer] is true, an ancestor widget must respond to tap down events by calling this method.

### selectPosition

```dart
void selectPosition({required SelectionChangedCause cause})
```

Move selection to the location of the last tap down.

{@template flutter.rendering.RenderEditable.selectPosition}
This method is mainly used to translate user inputs in global positions into a [TextSelection]. When used in conjunction with a [EditableText], the selection change is fed back into [TextEditingController.selection].

If you have a [TextEditingController], it's generally easier to programmatically manipulate its `value` or `selection` directly.
{@endtemplate}

### selectPositionAt

```dart
void selectPositionAt({
  required Offset from,
  Offset? to,
  required SelectionChangedCause cause,
})
```

Select text between the global positions [from] and [to].

[from] corresponds to the [TextSelection.baseOffset], and [to] corresponds to the [TextSelection.extentOffset].

### selectWord

```dart
void selectWord({required SelectionChangedCause cause})
```

Select a word around the location of the last tap down.

{@macro flutter.rendering.RenderEditable.selectPosition}

### selectWordEdge

```dart
void selectWordEdge({required SelectionChangedCause cause})
```

Move the selection to the beginning or end of a word.

{@macro flutter.rendering.RenderEditable.selectPosition}

### selectWordsInRange

```dart
void selectWordsInRange({
  required Offset from,
  Offset? to,
  required SelectionChangedCause cause,
})
```

Selects the set words of a paragraph that intersect a given range of global positions.

The set of words selected are not strictly bounded by the range of global positions.

The first and last endpoints of the selection will always be at the beginning and end of a word respectively.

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

Sets the screen position of the floating cursor and the text position closest to the cursor.

See also:

- [FloatingCursorDragState], which explains the floating cursor feature in detail.

### setPromptRectRange

```dart
void setPromptRectRange(TextRange? newRange)
```

Dismisses the currently displayed prompt rectangle and displays a new prompt rectangle over [newRange] in the given color [promptRectColor].

The prompt rectangle will only be requested on non-web iOS applications.

When set to null, the currently displayed prompt rectangle (if any) will be dismissed.

### startVerticalCaretMovement

```dart
VerticalCaretMovementRun startVerticalCaretMovement(
  TextPosition startPosition,
)
```

Starts a [VerticalCaretMovementRun] at the given location in the text, for handling consecutive vertical caret movements.

This can be used to handle consecutive upward/downward arrow key movements in an input field.

{@macro flutter.rendering.RenderEditable.verticalArrowKeyMovement}

The [VerticalCaretMovementRun.isValid] property indicates whether the text layout has changed and the vertical caret run is invalidated.

The caller should typically discard a [VerticalCaretMovementRun] when its [VerticalCaretMovementRun.isValid] becomes false, or on other occasions where the vertical caret run should be interrupted.

