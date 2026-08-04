---
title: KeyMessage
slug: KeyMessage-class
---

The assembled information converted from a native key message.

This class is deprecated, and will be removed. There is no direct substitute planned, since this class will no longer be necessary once [RawKeyEvent] and associated APIs are removed.

Native key messages, produced by physically pressing or releasing keyboard keys, are translated into two different event streams in Flutter:

- The [KeyEvent] stream, represented by [KeyMessage.events] (recommended).
- The [RawKeyEvent] stream, represented by [KeyMessage.rawEvent] (legacy, to be deprecated).

Either the [KeyEvent] stream or the [RawKeyEvent] stream alone provides a complete description of the keyboard messages, but in different event models. Flutter is still transitioning from the legacy model to the new model, therefore it dispatches both streams simultaneously until the transition is completed. [KeyMessage] is used to bundle the stream segments of both models from a native key message together for the convenience of propagation.

Typically, an application either processes [KeyMessage.events] or [KeyMessage.rawEvent], not both. For example, handling a [KeyMessage], means handling each event in [KeyMessage.events].

In advanced cases, a widget needs to process both streams at the same time. For example, [FocusNode] has an `onKey` that dispatches [RawKeyEvent]s and an `onKeyEvent` that dispatches [KeyEvent]s. To processes a [KeyMessage], it first calls `onKeyEvent` with each [KeyEvent] of [events], and then `onKey` with [rawEvent]. All callbacks are invoked regardless of their [KeyEventResult]. Their results are combined into the result of the node using [combineKeyEventResults].

```dart
// ignore: deprecated_member_use
void handleMessage(FocusNode node, KeyMessage message) {
  final List<KeyEventResult> results = <KeyEventResult>[];
  if (node.onKeyEvent != null) {
    for (final KeyEvent event in message.events) {
      results.add(node.onKeyEvent!(node, event));
    }
  }
  // ignore: deprecated_member_use
  if (node.onKey != null && message.rawEvent != null) {
    // ignore: deprecated_member_use
    results.add(node.onKey!(node, message.rawEvent!));
  }
  final KeyEventResult result = combineKeyEventResults(results);
  // Progress based on `result`...
}
```

## 构造函数

### new

```dart
const KeyMessage(List<KeyEvent> events, RawKeyEvent? rawEvent)
```

Create a [KeyMessage] by providing all information.

The [events] might be empty.

## 实例属性

### events
The list of [KeyEvent]s converted from the native key message.

A native key message is converted into multiple [KeyEvent]s in a regular event model. The [events] might contain zero or any number of [KeyEvent]s.

See also:

- [HardwareKeyboard], which describes the regular event model.
- [HardwareKeyboard.addHandler], [KeyboardListener], [Focus.onKeyEvent], where [KeyEvent]s are commonly used.

### rawEvent
The native key message in the form of a raw key event.

A native key message is sent to the framework in JSON and represented in a platform-specific form as [RawKeyEventData] and a platform-neutral form as [RawKeyEvent]. Their stream is not as regular as [KeyEvent]'s, but keeps as much native information and structure as possible.

The [rawEvent] field might be empty, for example, when the event converting system dispatches solitary synthesized events.

The [rawEvent] field will be deprecated in the future.

See also:

- [RawKeyboard.addListener], [RawKeyboardListener], [Focus.onKey], where [RawKeyEvent]s are commonly used.

