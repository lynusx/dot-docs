---
title: TextInputClient
slug: TextInputClient-mixin
---

An interface to receive information from [TextInput].

If [TextInputConfiguration.enableDeltaModel] is set to true, [DeltaTextInputClient] must be implemented instead of this class.

See also:

- [TextInput.attach]
- [EditableText], a [TextInputClient] implementation.
- [DeltaTextInputClient], a [TextInputClient] extension that receives granular information from the platform's text input.

## 实例属性

### currentAutofillScope
no setter
The [AutofillScope] this [TextInputClient] belongs to, if any.

It should return null if this [TextInputClient] does not need autofill support. For a [TextInputClient] that supports autofill, returning null causes it to participate in autofill alone.

See also:

- [AutofillGroup], a widget that creates an [AutofillScope] for its descendent autofillable [TextInputClient]s.

### currentTextEditingValue
no setter
The current state of the [TextEditingValue] held by this client.

## 实例方法

### connectionClosed

```dart
void connectionClosed()
```

Platform notified framework of closed connection.

[TextInputClient] should cleanup its connection and finalize editing.

### didChangeInputControl

```dart
void didChangeInputControl(
  TextInputControl? oldControl,
  TextInputControl? newControl,
)
```

The framework calls this method to notify that the text input control has been changed.

The [TextInputClient] may switch to the new text input control by hiding the old and showing the new input control.

See also:

- [TextInputControl.hide], a method to hide the old input control.
- [TextInputControl.show], a method to show the new input control.

### insertContent

```dart
void insertContent(KeyboardInsertedContent content)
```

Notify client about new content insertion from Android keyboard.

### insertTextPlaceholder

```dart
void insertTextPlaceholder(Size size)
```

Requests that the client add a text placeholder to reserve visual space in the text.

For example, this is called when responding to UIKit requesting a text placeholder be added at the current selection, such as when requesting additional writing space with iPadOS14 Scribble.

### onFocusReceived

```dart
bool onFocusReceived()
```

Notifies the client that the platform moved focus back to this input.

This is necessary to support autofill on some browsers (e.g. iOS Safari) that blur the text field and refocus it before autofilling.

Returns true if the client acquired focus, false otherwise.

### performAction

```dart
void performAction(TextInputAction action)
```

Requests that this client perform the given action.

### performPrivateCommand

```dart
void performPrivateCommand(String action, Map<String, dynamic> data)
```

Request from the input method that this client perform the given private command.

This can be used to provide domain-specific features that are only known between certain input methods and their clients.

See also:
- [performPrivateCommand](https://developer.android.com/reference/android/view/inputmethod/InputConnection#performPrivateCommand\(java.lang.String,%20android.os.Bundle\)), which is the Android documentation for performPrivateCommand, used to send a command from the input method.
- [sendAppPrivateCommand](https://developer.android.com/reference/android/view/inputmethod/InputMethodManager#sendAppPrivateCommand), which is the Android documentation for sendAppPrivateCommand, used to send a command to the input method.

### performSelector

```dart
void performSelector(String selectorName)
```

Performs the specified MacOS-specific selector from the `NSStandardKeyBindingResponding` protocol or user-specified selector from `DefaultKeyBinding.Dict`.

### removeTextPlaceholder

```dart
void removeTextPlaceholder()
```

Requests that the client remove the text placeholder.

### showAutocorrectionPromptRect

```dart
void showAutocorrectionPromptRect(int start, int end)
```

Requests that this client display a prompt rectangle for the given text range, to indicate the range of text that will be changed by a pending autocorrection.

This method will only be called on iOS.

### showToolbar

```dart
void showToolbar()
```

Requests that the client show the editing toolbar, for example when the platform changes the selection through a non-flutter method such as scribble.

### updateEditingValue

```dart
void updateEditingValue(TextEditingValue value)
```

Requests that this client update its editing state to the given value.

The new [value] is treated as user input and thus may subject to input formatting.

### updateFloatingCursor

```dart
void updateFloatingCursor(RawFloatingCursorPoint point)
```

Updates the floating cursor position and state.

See also:

- [FloatingCursorDragState], which explains the floating cursor feature in detail.

