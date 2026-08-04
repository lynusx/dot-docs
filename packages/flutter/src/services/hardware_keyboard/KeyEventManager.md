---
title: KeyEventManager
slug: KeyEventManager-class
---

A singleton class that processes key messages from the platform and dispatches converted messages accordingly.

This class is deprecated, and will be removed. There is no direct substitute planned, since this class will no longer be necessary once [RawKeyEvent] and associated APIs are removed.

[KeyEventManager] receives platform key messages by [handleKeyData] and [handleRawKeyMessage], sends converted events to [HardwareKeyboard] and [RawKeyboard] for recording keeping, and then dispatches the [KeyMessage] to [keyMessageHandler], the global message handler.

[KeyEventManager] is typically created, owned, and invoked by [ServicesBinding].

## On embedder implementation

Currently, Flutter has two sets of key event API pathways running in parallel.

- The "hardware key event" pathway receives messages from the "flutter/keydata" message channel (embedder API `FlutterEngineSendKeyEvent`) and dispatches [KeyEvent] to [HardwareKeyboard] and some methods such as [Focus.onKeyEvent].
- The deprecated "raw key event" pathway receives messages from the "flutter/keyevent" message channel ([SystemChannels.keyEvent]) and dispatches [RawKeyEvent] to [RawKeyboard] and [Focus.onKey] as well as similar methods. This pathway will be removed at a future date.

[KeyEventManager] resolves cross-platform compatibility of keyboard implementations, since legacy platforms might have not implemented the new key data API and only send raw key data on each key message. [KeyEventManager] recognizes the platform support by detecting whether a message comes from platform channel "flutter/keyevent" before one from "flutter/keydata", or vice versa, at the beginning of the app.

- If a "flutter/keydata" message is received first, then this platform is considered a modern platform. The hardware key events are stored, and dispatched only when a raw key message is received.
- If a "flutter/keyevent" message is received first, then this platform is considered a legacy platform. The raw key event is transformed into a hardware key event at best effort. No messages from "flutter/keydata" are expected. This behavior has been deprecated, and will be removed at a future date.

Therefore, to correctly implement a platform that supports `FlutterEngineSendKeyEvent`, the platform must ensure that `FlutterEngineSendKeyEvent` is called before sending a message to "flutter/keyevent" at the beginning of the app, and every physical key event is ended with a "flutter/keyevent" message.

## 构造函数

### new

```dart
KeyEventManager(HardwareKeyboard _hardwareKeyboard, RawKeyboard _rawKeyboard)
```

Create an instance.

This is typically only called by [ServicesBinding].

## 实例属性

### keyMessageHandler
The global entrance which handles all key events sent to Flutter.

This handler is deprecated and will be removed. Use [HardwareKeyboard.addHandler]/[HardwareKeyboard.removeHandler] instead.

Typical applications use [WidgetsBinding], where this field is set by the focus system (see `FocusManager`) on startup to a function that dispatches incoming events to the focus system, including `FocusNode.onKey`, `FocusNode.onKeyEvent`, and `Shortcuts`. In this case, the application does not need to read, assign, or invoke this value.

For advanced uses, the application can "patch" this callback. See below for details.

## Handlers and event results

Roughly speaking, Flutter processes each native key event with the following phases:

1. Platform-side pre-filtering, sometimes used for IME. 2. The key event system. 3. The text input system. 4. Other native components (possibly non-Flutter).

Each phase will conclude with a boolean called an "event result". If the result is true, this phase _handles_ the event and prevents the event from being propagated to the next phase. This mechanism allows shortcuts such as "Ctrl-C" to not generate a text "C" in the text field, or shortcuts that are not handled by any components to trigger special alerts (such as the "bonk" noise on macOS).

In the second phase, known as "the key event system", the event is dispatched to several destinations: [RawKeyboard]'s listeners, [HardwareKeyboard]'s handlers, and [keyMessageHandler]. All destinations will always receive the event regardless of the handlers' results. If any handler's result is true, then the overall result of the second phase is true, and event propagation is stopped.

See also:

- [RawKeyboard.addListener], which adds a raw keyboard listener.
- [RawKeyboardListener], which is also implemented by adding a raw keyboard listener.
- [HardwareKeyboard.addHandler], which adds a hardware keyboard handler.

## Advanced usages: Manual assignment or patching

If you are not using the focus system to manage focus, set this attribute to a [KeyMessageHandler] that returns true if the propagation on the platform should not be continued. If this field is null, key events will be assumed to not have been handled by Flutter, a result of "false".

Even if you are using the focus system, you might also want to do more than the focus system allows. In these cases, you can _patch_ [keyMessageHandler] by setting it to a callback that performs your tasks and calls the original callback in between (or not at all.)

Patching [keyMessageHandler] can not be reverted. You should always assume that another component might have patched it before you and after you. This means that you might want to write your own global notification manager, to which callbacks can be added and removed.

You should not patch [keyMessageHandler] until the `FocusManager` has assigned its callback. This is assured during any time within the widget lifecycle (such as `initState`), or after calling `WidgetManager.instance`.

{@tool dartpad}
This example shows how to process key events that are not handled by any focus handler (such as `Shortcuts`) by patching [keyMessageHandler].

The app prints out any key events that are not handled by the app body. Try typing something in the first text field. These key presses are not handled by `Shortcuts` and will be sent to the fallback handler and printed out. Now try some text shortcuts, such as Ctrl+A. The KeyA press is handled as a shortcut, and is not sent to the fallback handler and so is not printed out.

The key widget is `FallbackKeyEventRegistrar`, a necessity class to allow reversible patching. `FallbackFocus` and `FallbackFocusNode` are also useful to recognize the widget tree's structure. `FallbackDemo` is an example of using them in an app.

** See code in examples/api/lib/widgets/hardware_keyboard/key_event_manager.0.dart **
{@end-tool}

See also:

- [HardwareKeyboard.addHandler], which accepts multiple global handlers to process [KeyEvent]s

## 实例方法

### clearState

```dart
void clearState()
```

Reset the inferred platform transit mode and related states.

This method is only used in unit tests. In release mode, this is a no-op.

### handleKeyData

```dart
bool handleKeyData(ui.KeyData data)
```

Dispatch a key data to global and leaf listeners.

This method is the handler to the global `onKeyData` API.

This handler is deprecated, and will be removed. Use [HardwareKeyboard.addHandler] instead.

### handleRawKeyMessage

```dart
Future<Map<String, dynamic>> handleRawKeyMessage(dynamic message)
```

Handles a raw key message.

This method is the handler to [SystemChannels.keyEvent], processing the JSON form of the native key message and returns the responds for the channel.

This handler is deprecated, and will be removed. Use [HardwareKeyboard.addHandler] instead.

