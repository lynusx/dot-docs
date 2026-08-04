---
title: TextInputConnection
slug: TextInputConnection-class
---

An interface for interacting with a text input control.

See also:

- [TextInput.attach], a method used to establish a [TextInputConnection] between the system's text input and a [TextInputClient].
- [EditableText], a [TextInputClient] that connects to and interacts with the system's text input using a [TextInputConnection].

## 静态方法

### debugResetId

```dart
void debugResetId({int to = 1})
```

Resets the internal ID counter for testing purposes.

This call has no effect when asserts are disabled. Calling it from application code will likely break text input for the application.

## 实例属性

### attached
no setter
Whether this connection is currently interacting with the text input control.

### scribbleInProgress
no setter
Whether there is currently a Scribble interaction in progress.

This is used to make sure selection handles are shown when UIKit changes the selection during a Scribble interaction.

## 实例方法

### close

```dart
void close()
```

Stop interacting with the text input control.

After calling this method, the text input control might disappear if no other client attaches to it within this animation frame.

### connectionClosedReceived

```dart
void connectionClosedReceived()
```

Platform sent a notification informing the connection is closed.

[TextInputConnection] should clean current client connection.

### requestAutofill

```dart
void requestAutofill()
```

Requests the system autofill UI to appear.

Currently only works on Android. Other platforms do not respond to this message.

See also:

- [EditableText], a [TextInputClient] that calls this method when focused.

### setCaretRect

```dart
void setCaretRect(Rect rect)
```

Sends the coordinates of caret rect. This is used on macOS for positioning the accent selection menu.

### setComposingRect

```dart
void setComposingRect(Rect rect)
```

Send the smallest rect that covers the text in the client that's currently being composed.

If any of the 4 coordinates of the given [Rect] is not finite, a [Rect] of size (-1, -1) will be sent instead.

This information is used for positioning the IME candidates menu on each platform.

### setEditableSizeAndTransform

```dart
void setEditableSizeAndTransform(
  Size editableBoxSize,
  Matrix4 transform,
)
```

Send the size and transform of the editable text to engine.

The values are sent as platform messages so they can be used on web for example to correctly position and size the html input field.

1. [editableBoxSize]: size of the render editable box.

2. [transform]: a matrix that maps the local paint coordinate system to the [PipelineOwner.rootNode].

### setEditingState

```dart
void setEditingState(TextEditingValue value)
```

Requests that the text input control change its internal state to match the given state.

### setSelectionRects

```dart
void setSelectionRects(List<SelectionRect> selectionRects)
```

Send the bounding boxes of the current selected glyphs in the client to the platform's text input plugin.

These are used by the engine during a UIDirectScribbleInteraction.

### setStyle

```dart
void setStyle({
  required String? fontFamily,
  required double? fontSize,
  required FontWeight? fontWeight,
  required TextDirection textDirection,
  required TextAlign textAlign,
})
```

Send text styling information.

This information is used by the Flutter Web Engine to change the style of the hidden native input's content. Hence, the content size will match to the size of the editable widget's content.

### show

```dart
void show()
```

Requests that the text input control become visible.

### updateConfig

```dart
void updateConfig(TextInputConfiguration configuration)
```

Requests that the text input control update itself according to the new [TextInputConfiguration].

### updateStyle

```dart
void updateStyle(TextInputStyle style)
```

Send text styling information.

This information is used by the Flutter Web Engine to change the style of the hidden native input's content. Hence, the content size will match to the size of the editable widget's content.

