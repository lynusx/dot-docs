---
title: TextSelectionGestureDetectorBuilder
slug: TextSelectionGestureDetectorBuilder-class
---

Builds a [TextSelectionGestureDetector] to wrap an [EditableText].

The class implements sensible defaults for many user interactions with an [EditableText] (see the documentation of the various gesture handler methods, e.g. [onTapDown], [onForcePressStart], etc.). Subclasses of [TextSelectionGestureDetectorBuilder] can change the behavior performed in responds to these gesture events by overriding the corresponding handler methods of this class.

The resulting [TextSelectionGestureDetector] to wrap an [EditableText] is obtained by calling [buildGestureDetector].

A [TextSelectionGestureDetectorBuilder] must be provided a [TextSelectionGestureDetectorBuilderDelegate], from which information about the [EditableText] may be obtained. Typically, the [State] of the widget that builds the [EditableText] implements this interface, and then passes itself as the [delegate].

See also:

- [TextField], which uses a subclass to implement the Material-specific gesture logic of an [EditableText].
- [CupertinoTextField], which uses a subclass to implement the Cupertino-specific gesture logic of an [EditableText].

## 构造函数

### new

```dart
TextSelectionGestureDetectorBuilder({
  required TextSelectionGestureDetectorBuilderDelegate delegate,
})
```

Creates a [TextSelectionGestureDetectorBuilder].

## 实例属性

### delegate
The delegate for this [TextSelectionGestureDetectorBuilder].

The delegate provides the builder with information about what actions can currently be performed on the text field. Based on this, the builder adds the correct gesture handlers to the gesture detector.

Typically implemented by a [State] of a widget that builds an [EditableText].

### editableText
no setter
The [State] of the [EditableText] for which the builder will provide a [TextSelectionGestureDetector].

### onUserTapAlwaysCalled
no setter
Whether the provided [onUserTap] callback should be dispatched on every tap or only non-consecutive taps.

Defaults to false.

### renderEditable
no setter
The [RenderObject] of the [EditableText] for which the builder will provide a [TextSelectionGestureDetector].

### shouldShowSelectionHandles
no setter
Whether to show the selection handles.

It is based on the signal source when [onTapDown], [onSecondaryTapDown], [onDragSelectionStart], is called. This getter will return true if the current [onTapDown], [onSecondaryTapDown], or [onDragSelectionStart] event is triggered by a touch or a stylus.

### shouldShowSelectionToolbar
no setter
Whether to show the selection toolbar.

It is based on the signal source when [onTapDown], [onSecondaryTapDown], [onDragSelectionStart], or [onForcePressStart] is called. This getter will return true if the current [onTapDown], or [onDragSelectionStart] event is triggered by a touch or a stylus. It will always return true for the current [onSecondaryTapDown] or [onForcePressStart] event.

## 实例方法

### buildGestureDetector

```dart
Widget buildGestureDetector({
  Key? key,
  HitTestBehavior? behavior,
  required Widget child,
})
```

Returns a [TextSelectionGestureDetector] configured with the handlers provided by this builder.

The [child] or its subtree should contain an [EditableText] whose key is the [GlobalKey] provided by the [delegate]'s [TextSelectionGestureDetectorBuilderDelegate.editableTextKey].

### onDoubleTapDown

```dart
void onDoubleTapDown(TapDragDownDetails details)
```

Handler for [TextSelectionGestureDetector.onDoubleTapDown].

By default, it selects a word through [RenderEditable.selectWord] if selectionEnabled and shows toolbar if necessary.

See also:

- [TextSelectionGestureDetector.onDoubleTapDown], which triggers this callback.

### onDragSelectionEnd

```dart
void onDragSelectionEnd(TapDragEndDetails details)
```

Handler for [TextSelectionGestureDetector.onDragSelectionEnd].

By default, it cleans up the state used for handling certain built-in behaviors.

See also:

- [TextSelectionGestureDetector.onDragSelectionEnd], which triggers this callback.

### onDragSelectionStart

```dart
void onDragSelectionStart(TapDragStartDetails details)
```

Handler for [TextSelectionGestureDetector.onDragSelectionStart].

By default, it selects a text position specified in [details].

See also:

- [TextSelectionGestureDetector.onDragSelectionStart], which triggers this callback.

### onDragSelectionUpdate

```dart
void onDragSelectionUpdate(TapDragUpdateDetails details)
```

Handler for [TextSelectionGestureDetector.onDragSelectionUpdate].

By default, it updates the selection location specified in the provided details objects.

See also:

- [TextSelectionGestureDetector.onDragSelectionUpdate], which triggers this callback./lib/src/material/text_field.dart

### onForcePressEnd

```dart
void onForcePressEnd(ForcePressDetails details)
```

Handler for [TextSelectionGestureDetector.onForcePressEnd].

By default, it selects words in the range specified in [details] and shows toolbar if it is necessary.

This callback is only applicable when force press is enabled.

See also:

- [TextSelectionGestureDetector.onForcePressEnd], which triggers this callback.

### onForcePressStart

```dart
void onForcePressStart(ForcePressDetails details)
```

Handler for [TextSelectionGestureDetector.onForcePressStart].

By default, it selects the word at the position of the force press, if selection is enabled.

This callback is only applicable when force press is enabled.

See also:

- [TextSelectionGestureDetector.onForcePressStart], which triggers this callback.

### onSecondaryTap

```dart
void onSecondaryTap()
```

Handler for [TextSelectionGestureDetector.onSecondaryTap].

By default, selects the word if possible and shows the toolbar.

### onSecondaryTapDown

```dart
void onSecondaryTapDown(TapDownDetails details)
```

Handler for [TextSelectionGestureDetector.onSecondaryTapDown].

See also:

- [TextSelectionGestureDetector.onSecondaryTapDown], which triggers this callback.
- [onSecondaryTap], which is typically called after this.

### onSingleLongTapCancel

```dart
void onSingleLongTapCancel()
```

Handler for [TextSelectionGestureDetector.onSingleLongTapCancel].

By default, it hides the magnifier and the floating cursor if necessary.

See also:

- [TextSelectionGestureDetector.onSingleLongTapCancel], which triggers this callback.

### onSingleLongTapEnd

```dart
void onSingleLongTapEnd(LongPressEndDetails details)
```

Handler for [TextSelectionGestureDetector.onSingleLongTapEnd].

By default, it shows toolbar if necessary.

See also:

- [TextSelectionGestureDetector.onSingleLongTapEnd], which triggers this callback.

### onSingleLongTapMoveUpdate

```dart
void onSingleLongTapMoveUpdate(LongPressMoveUpdateDetails details)
```

Handler for [TextSelectionGestureDetector.onSingleLongTapMoveUpdate].

By default, it updates the selection location specified in [details] if selection is enabled.

See also:

- [TextSelectionGestureDetector.onSingleLongTapMoveUpdate], which triggers this callback.

### onSingleLongTapStart

```dart
void onSingleLongTapStart(LongPressStartDetails details)
```

Handler for [TextSelectionGestureDetector.onSingleLongTapStart].

By default, it selects text position specified in [details] if selection is enabled.

See also:

- [TextSelectionGestureDetector.onSingleLongTapStart], which triggers this callback.

### onSingleTapCancel

```dart
void onSingleTapCancel()
```

Handler for [TextSelectionGestureDetector.onSingleTapCancel].

By default, it serves as placeholder to enable subclass override.

See also:

- [TextSelectionGestureDetector.onSingleTapCancel], which triggers this callback.

### onSingleTapUp

```dart
void onSingleTapUp(TapDragUpDetails details)
```

Handler for [TextSelectionGestureDetector.onSingleTapUp].

By default, it selects word edge if selection is enabled.

See also:

- [TextSelectionGestureDetector.onSingleTapUp], which triggers this callback.

### onTapDown

```dart
void onTapDown(TapDragDownDetails details)
```

Handler for [TextSelectionGestureDetector.onTapDown].

By default, it forwards the tap to [RenderEditable.handleTapDown] and sets [shouldShowSelectionToolbar] to true if the tap was initiated by a finger or stylus.

See also:

- [TextSelectionGestureDetector.onTapDown], which triggers this callback.

### onTapTrackReset

```dart
void onTapTrackReset()
```

Handler for [TextSelectionGestureDetector.onTapTrackReset].

See also:

- [TextSelectionGestureDetector.onTapTrackReset], which triggers this callback.

### onTapTrackStart

```dart
void onTapTrackStart()
```

Handler for [TextSelectionGestureDetector.onTapTrackStart].

See also:

- [TextSelectionGestureDetector.onTapTrackStart], which triggers this callback.

### onTripleTapDown

```dart
void onTripleTapDown(TapDragDownDetails details)
```

Handler for [TextSelectionGestureDetector.onTripleTapDown].

By default, it selects a paragraph if [TextSelectionGestureDetectorBuilderDelegate.selectionEnabled] is true and shows the toolbar if necessary.

See also:

- [TextSelectionGestureDetector.onTripleTapDown], which triggers this callback.

### onUserTap

```dart
void onUserTap()
```

Handler for [TextSelectionGestureDetector.onUserTap].

By default, it serves as placeholder to enable subclass override.

See also:

- [TextSelectionGestureDetector.onUserTap], which triggers this callback.
- [TextSelectionGestureDetector.onUserTapAlwaysCalled], which controls whether this callback is called only on the first tap in a series of taps.

