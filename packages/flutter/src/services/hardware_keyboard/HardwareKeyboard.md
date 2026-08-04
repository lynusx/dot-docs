---
title: HardwareKeyboard
slug: HardwareKeyboard-class
---

Manages key events from hardware keyboards.

[HardwareKeyboard] manages all key events of the Flutter application from hardware keyboards (in contrast to on-screen keyboards). It receives key data from the native platform, dispatches key events to registered handlers, and records the keyboard state.

To stay notified whenever keys are pressed, held, or released, add a handler with [addHandler]. To only be notified when a specific part of the app is focused, use a [Focus] widget's `onFocusChanged` attribute instead of [addHandler]. Handlers should be removed with [removeHandler] when notification is no longer necessary, or when the handler is being disposed.

To query whether a key is being held, or a lock mode is enabled, use [physicalKeysPressed], [logicalKeysPressed], or [lockModesEnabled]. These states will have been updated with the event when used during a key event handler.

The singleton [HardwareKeyboard] instance is held by the [ServicesBinding] as [ServicesBinding.keyboard], and can be conveniently accessed using the [HardwareKeyboard.instance] static accessor.

## Event model

Flutter uses a universal event model ([KeyEvent]) and key options ([LogicalKeyboardKey] and [PhysicalKeyboardKey]) regardless of the native platform, while preserving platform-specific features as much as possible.

[HardwareKeyboard] guarantees that the key model is "regularized": The key event stream consists of "key tap sequences", where a key tap sequence is defined as one [KeyDownEvent], zero or more [KeyRepeatEvent]s, and one [KeyUpEvent] in order, all with the same physical key and logical key.

Example:

- Tap and hold key A, US layout:
- KeyDownEvent(physicalKey: keyA, logicalKey: keyA, character: "a")
- KeyRepeatEvent(physicalKey: keyA, logicalKey: keyA, character: "a")
- KeyUpEvent(physicalKey: keyA, logicalKey: keyA)
- Press ShiftLeft, tap key A, then release ShiftLeft, US layout:
- KeyDownEvent(physicalKey: shiftLeft, logicalKey: shiftLeft)
- KeyDownEvent(physicalKey: keyA, logicalKey: keyA, character: "A")
- KeyRepeatEvent(physicalKey: keyA, logicalKey: keyA, character: "A")
- KeyUpEvent(physicalKey: keyA, logicalKey: keyA)
- KeyUpEvent(physicalKey: shiftLeft, logicalKey: shiftLeft)
- Tap key Q, French layout:
- KeyDownEvent(physicalKey: keyA, logicalKey: keyQ, character: "q")
- KeyUpEvent(physicalKey: keyA, logicalKey: keyQ)
- Tap CapsLock:
- KeyDownEvent(physicalKey: capsLock, logicalKey: capsLock)
- KeyUpEvent(physicalKey: capsLock, logicalKey: capsLock)

When the Flutter application starts, all keys are released, and all lock modes are disabled. Upon key events, [HardwareKeyboard] will update its states, then dispatch callbacks: [KeyDownEvent]s and [KeyUpEvent]s set or reset the pressing state, while [KeyDownEvent]s also toggle lock modes.

Flutter will try to synchronize with the ground truth of keyboard states using synthesized events ([KeyEvent.synthesized]), subject to the availability of the platform. The desynchronization can be caused by non-empty initial state or a change in the focused window or application. For example, if CapsLock is enabled when the application starts, then immediately before the first key event, a synthesized [KeyDownEvent] and [KeyUpEvent] of CapsLock will be dispatched.

The resulting event stream does not map one-to-one to the native key event stream. Some native events might be skipped, while some events might be synthesized and do not correspond to native events. Synthesized events will be indicated by [KeyEvent.synthesized].

Example:

- Flutter starts with CapsLock on, the first press of keyA:
- KeyDownEvent(physicalKey: capsLock, logicalKey: capsLock, synthesized: true)
- KeyUpEvent(physicalKey: capsLock, logicalKey: capsLock, synthesized: true)
- KeyDownEvent(physicalKey: keyA, logicalKey: keyA, character: "a")
- While holding ShiftLeft, lose window focus, release shiftLeft, then focus back and press keyA:
- KeyUpEvent(physicalKey: shiftLeft, logicalKey: shiftLeft, synthesized: true)
- KeyDownEvent(physicalKey: keyA, logicalKey: keyA, character: "a")

Flutter does not distinguish between multiple keyboards. Flutter will process all events as if they come from a single keyboard, and try to resolve any conflicts and provide a regularized key event stream, which can deviate from the ground truth.

See also:

- [KeyDownEvent], [KeyRepeatEvent], and [KeyUpEvent], the classes used to describe specific key events.
- [instance], the singleton instance of this class.

## 静态属性

### instance
no setter
Provides convenient access to the current [HardwareKeyboard] singleton from the [ServicesBinding] instance.

## 实例属性

### isAltPressed
no setter
Returns true if a logical ALT modifier key is pressed, regardless of which side of the keyboard it is on.

The `AltGr` key that appears on some keyboards is considered to be the same as [LogicalKeyboardKey.altRight] on some platforms (notably Android). On platforms that can distinguish between `altRight` and `altGr`, a press of `AltGr` will not return true here, and will need to be tested for separately.

Use [isLogicalKeyPressed] if you need to know which alt key was pressed.

### isControlPressed
no setter
Returns true if a logical CTRL modifier key is pressed, regardless of which side of the keyboard it is on.

Use [isLogicalKeyPressed] if you need to know which control key was pressed.

### isMetaPressed
no setter
Returns true if a logical META modifier key is pressed, regardless of which side of the keyboard it is on.

Use [isLogicalKeyPressed] if you need to know which meta key was pressed.

### isShiftPressed
no setter
Returns true if a logical SHIFT modifier key is pressed, regardless of which side of the keyboard it is on.

Use [isLogicalKeyPressed] if you need to know which shift key was pressed.

### lockModesEnabled
no setter
The set of [KeyboardLockMode] that are enabled.

Lock keys, such as CapsLock, are logical keys that toggle their respective boolean states on key down events. Such flags are usually used as modifier to other keys or events.

If called from a key event handler, the result will already include the effect of the event.

### logicalKeysPressed
no setter
The set of [LogicalKeyboardKey]s that are pressed.

If called from a key event handler, the result will already include the effect of the event.

See also:

- [physicalKeysPressed], which tells if a physical key is being pressed.

### physicalKeysPressed
no setter
The set of [PhysicalKeyboardKey]s that are pressed.

If called from a key event handler, the result will already include the effect of the event.

See also:

- [logicalKeysPressed], which tells if a logical key is being pressed.

## 实例方法

### addHandler

```dart
void addHandler(KeyEventCallback handler)
```

Register a listener that is called every time a hardware key event occurs.

All registered handlers will be invoked in order regardless of their return value. The return value indicates whether Flutter "handles" the event. If any handler returns true, the event will not be propagated to other native components in the add-to-app scenario.

If an object added a handler, it must remove the handler before it is disposed.

If used during event dispatching, the addition will not take effect until after the dispatching.

See also:

- [removeHandler], which removes the handler.

### clearState

```dart
void clearState()
```

Clear all keyboard states and additional handlers.

All handlers are removed except for the first one, which is added by [ServicesBinding].

This is used by the testing framework to make sure that tests are hermetic.

### handleKeyEvent

```dart
bool handleKeyEvent(KeyEvent event)
```

Process a new [KeyEvent] by recording the state changes and dispatching to handlers.

Returns true if any handler handled the event.

### isLogicalKeyPressed

```dart
bool isLogicalKeyPressed(LogicalKeyboardKey key)
```

Returns true if the given [LogicalKeyboardKey] is pressed, according to the [HardwareKeyboard].

### isPhysicalKeyPressed

```dart
bool isPhysicalKeyPressed(PhysicalKeyboardKey key)
```

Returns true if the given [PhysicalKeyboardKey] is pressed, according to the [HardwareKeyboard].

### lookUpLayout

```dart
LogicalKeyboardKey? lookUpLayout(PhysicalKeyboardKey physicalKey)
```

Returns the logical key that corresponds to the given pressed physical key.

Returns null if the physical key is not currently pressed.

### removeHandler

```dart
void removeHandler(KeyEventCallback handler)
```

Stop calling the given listener every time a hardware key event occurs.

The `handler` argument must be [identical] to the one used in [addHandler]. If multiple exist, the first one will be removed. If none is found, then this method is a no-op.

If used during event dispatching, the removal will not take effect until after the event has been dispatched.

### syncKeyboardState

```dart
Future<void> syncKeyboardState()
```

Query the engine and update _pressedKeys accordingly to the engine answer. Both the framework and the engine maintain a state of the current pressed keys. There are edge cases, related to startup and restart, where the framework needs to resynchronize its keyboard state.

