---
title: TextInputControl
slug: TextInputControl-mixin
---

An interface for implementing text input controls that receive text editing state changes and visual input control requests.

Editing state changes and input control requests are sent by the framework when the editing state of the attached text input client changes, or it requests the input control to be shown or hidden, for example.

The input control can be installed with [TextInput.setInputControl], and the default platform text input control can be restored with [TextInput.restorePlatformInputControl].

The [TextInputControl] class must be extended. [TextInputControl] implementations should call [TextInput.updateEditingValue] to send user input to the attached input client.

{@tool dartpad}
This example illustrates a basic [TextInputControl] implementation.

** See code in examples/api/lib/services/text_input/text_input_control.0.dart **
{@end-tool}

See also:

- [TextInput.setInputControl], a method to install a custom text input control.
- [TextInput.restorePlatformInputControl], a method to restore the default platform text input control.
- [TextInput.updateEditingValue], a method to send user input to the framework.

## 实例方法

### attach

```dart
void attach(
  TextInputClient client,
  TextInputConfiguration configuration,
)
```

Requests the text input control to attach to the given input client.

This method is called when a text input client is attached. The input control should update its configuration to match the client's configuration.

### detach

```dart
void detach(TextInputClient client)
```

Requests the text input control to detach from the given input client.

This method is called when a text input client is detached. The input control should release any resources allocated for the client.

### finishAutofillContext

```dart
void finishAutofillContext({bool shouldSave = true})
```

Requests that the autofill context is finalized.

See also:

- [TextInput.finishAutofillContext]

### hide

```dart
void hide()
```

Requests that the text input control is hidden.

This method is called when the input control should hide.

### requestAutofill

```dart
void requestAutofill()
```

Requests autofill from the text input control.

This method is called when the autofill UI should appear.

### setCaretRect

```dart
void setCaretRect(Rect rect)
```

Informs the text input control about caret area changes.

This method is called when the attached input client's caret area changes.

### setComposingRect

```dart
void setComposingRect(Rect rect)
```

Informs the text input control about composing area changes.

This method is called when the attached input client's composing area changes.

### setEditableSizeAndTransform

```dart
void setEditableSizeAndTransform(
  Size editableBoxSize,
  Matrix4 transform,
)
```

Informs the text input control about client position changes.

This method is called on when the input control should position itself in relation to the attached input client.

### setEditingState

```dart
void setEditingState(TextEditingValue value)
```

Informs the text input control about editing state changes.

This method is called when the editing state of the attached input client has changed.

### setSelectionRects

```dart
void setSelectionRects(List<SelectionRect> selectionRects)
```

Informs the text input control about selection area changes.

This method is called when the attached input client's selection area changes.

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

Informs the text input control about text style changes.

This method is called on the when the attached input client's text style changes.

### show

```dart
void show()
```

Requests that the text input control is shown.

This method is called when the input control should become visible.

### updateConfig

```dart
void updateConfig(TextInputConfiguration configuration)
```

Informs the text input control about input configuration changes.

This method is called when the configuration of the attached input client has changed.

### updateStyle

```dart
void updateStyle(TextInputStyle style)
```

Informs the text input control about text style changes.

This method is called on the when the attached input client's text style changes.

