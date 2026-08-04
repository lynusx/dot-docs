---
title: TextInput
slug: TextInput-class
---

An low-level interface to the system's text input control.

To start interacting with the system's text input control, call [attach] to establish a [TextInputConnection] between the system's text input control and a [TextInputClient]. The majority of commands available for interacting with the text input control reside in the returned [TextInputConnection]. The communication between the system text input and the [TextInputClient] is asynchronous.

The platform text input plugin (which represents the system's text input) and the [TextInputClient] usually maintain their own text editing states ([TextEditingValue]) separately. They must be kept in sync as long as the [TextInputClient] is connected. The following methods can be used to send [TextEditingValue] to update the other party, when either party's text editing states change:

- The [TextInput.attach] method allows a [TextInputClient] to establish a connection to the text input. An optional field in its `configuration` parameter can be used to specify an initial value for the platform text input plugin's [TextEditingValue].

- The [TextInputClient] sends its [TextEditingValue] to the platform text input plugin using [TextInputConnection.setEditingState].

- The platform text input plugin sends its [TextEditingValue] to the connected [TextInputClient] via a "TextInput.setEditingState" message.

- When autofill happens on a disconnected [TextInputClient], the platform text input plugin sends the [TextEditingValue] to the connected [TextInputClient]'s [AutofillScope], and the [AutofillScope] will further relay the value to the correct [TextInputClient].

When synchronizing the [TextEditingValue]s, the communication may get stuck in an infinite when both parties are trying to send their own update. To mitigate the problem, only [TextInputClient]s are allowed to alter the received [TextEditingValue]s while platform text input plugins are to accept the received [TextEditingValue]s unmodified. More specifically:

- When a [TextInputClient] receives a new [TextEditingValue] from the platform text input plugin, it's allowed to modify the value (for example, apply [TextInputFormatter]s). If it decides to do so, it must send the updated [TextEditingValue] back to the platform text input plugin to keep the [TextEditingValue]s in sync.

- When the platform text input plugin receives a new value from the connected [TextInputClient], it must accept the new value as-is, to avoid sending back an updated value.

See also:

- [TextField], a widget in which the user may enter text.
- [EditableText], a [TextInputClient] that connects to [TextInput] when it wants to take user input from the keyboard.

## 静态属性

### scribbleClients
no setter
Used for testing within the Flutter SDK to get the currently registered [ScribbleClient] list.

## 静态方法

### attach

```dart
TextInputConnection attach(
  TextInputClient client,
  TextInputConfiguration configuration,
)
```

Begin interacting with the text input control.

Calling this function helps multiple clients coordinate about which one is currently interacting with the text input control. The returned [TextInputConnection] provides an interface for actually interacting with the text input control.

A client that no longer wishes to interact with the text input control should call [TextInputConnection.close] on the returned [TextInputConnection].

### ensureInitialized

```dart
void ensureInitialized()
```

Ensure that a [TextInput] instance has been set up so that the platform can handle messages on the text input method channel.

### finishAutofillContext

```dart
void finishAutofillContext({bool shouldSave = true})
```

Finishes the current autofill context, and potentially saves the user input for future use if `shouldSave` is true.

Typically, this method should be called when the user has finalized their input. For example, in a [Form], it's typically done immediately before or after its content is submitted.

The topmost [AutofillGroup]s also call [finishAutofillContext] automatically when they are disposed. The default behavior can be overridden in [AutofillGroup.onDisposeAction].

{@template flutter.services.TextInput.finishAutofillContext}
An autofill context is a collection of input fields that live in the platform's text input plugin. The platform is encouraged to save the user input stored in the current autofill context before the context is destroyed, when [TextInput.finishAutofillContext] is called with `shouldSave` set to true.

Currently, there can only be at most one autofill context at any given time. When any input field in an [AutofillGroup] requests for autofill (which is done automatically when an autofillable [EditableText] gains focus), the current autofill context will merge the content of that [AutofillGroup] into itself. When there isn't an existing autofill context, one will be created to hold the newly added input fields from the group.

Once added to an autofill context, an input field will stay in the context until the context is destroyed. To prevent leaks, call [TextInput.finishAutofillContext] to signal the text input plugin that the user has finalized their input in the current autofill context. The platform text input plugin either encourages or discourages the platform from saving the user input based on the value of the `shouldSave` parameter. The platform usually shows a "Save for autofill?" prompt for user confirmation.
{@endtemplate}

On many platforms, calling [finishAutofillContext] shows the save user input dialog and disrupts the user's flow. Ideally the dialog should only be shown no more than once for every screen. Consider removing premature [finishAutofillContext] calls to prevent showing the save user input UI too frequently. However, calling [finishAutofillContext] when there's no existing autofill context usually does not bring up the save user input UI.

See also:

- [EditableText.autofillHints] for autofill save troubleshooting tips.
- [AutofillGroup.onDisposeAction], a configurable action that runs when a topmost [AutofillGroup] is getting disposed.

### registerScribbleElement

```dart
void registerScribbleElement(
  String elementIdentifier,
  ScribbleClient scribbleClient,
)
```

Registers a [ScribbleClient] with [elementIdentifier] that can be focused by the engine.

For example, the registered [ScribbleClient] list is used to respond to UIIndirectScribbleInteraction on an iPad.

### restorePlatformInputControl

```dart
void restorePlatformInputControl()
```

Restores the default platform text input control.

See also:

- [TextInput.setInputControl], a method to set a custom input control, or to remove the visual input control.

### setChannel

```dart
void setChannel(MethodChannel newChannel)
```

Set the [MethodChannel] used to communicate with the system's text input control.

This is only meant for testing within the Flutter SDK. Changing this will break the ability to input text. This has no effect if asserts are disabled.

### setInputControl

```dart
void setInputControl(TextInputControl? newControl)
```

Sets the current text input control.

The current text input control receives text input state changes and visual text input control requests, such as showing and hiding the input control, from the framework.

Setting the current text input control as `null` removes the visual text input control.

See also:

- [TextInputControl], an interface for implementing text input controls.
- [TextInput.restorePlatformInputControl], a method to restore the default platform text input control.

### unregisterScribbleElement

```dart
void unregisterScribbleElement(String elementIdentifier)
```

Unregisters a [ScribbleClient] with [elementIdentifier].

### updateEditingValue

```dart
void updateEditingValue(TextEditingValue value)
```

Updates the editing value of the attached input client.

This method should be called by the text input control implementation to send editing value updates to the attached input client.

## 实例属性

### scribbleInProgress
no setter
Returns true if a scribble interaction is currently happening.

