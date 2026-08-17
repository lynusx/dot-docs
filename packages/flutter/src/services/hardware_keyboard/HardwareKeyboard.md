---
title: HardwareKeyboard
slug: HardwareKeyboard-class
---

管理来自硬件键盘的按键事件。

[HardwareKeyboard] 管理 Flutter 应用中所有来自硬件键盘（相对于屏幕键盘而言）的按键事件。它从原生平台接收按键数据，把按键事件分发给已注册的处理程序，并记录键盘状态。

若要在按键被按下、按住或释放时持续收到通知，请用 [addHandler] 添加处理程序。如果只想在应用的特定部分获得焦点时收到通知，请改用 [Focus] 组件的 `onFocusChanged` 属性，而不是 [addHandler]。当不再需要通知，或处理程序正被销毁时，应使用 [removeHandler] 移除该处理程序。

若要查询某个按键是否正被按住，或某个锁定模式是否已启用，请使用 [physicalKeysPressed]、[logicalKeysPressed] 或 [lockModesEnabled]。在按键事件处理程序中使用这些状态时，它们已经包含了该事件带来的更新。

单例的 [HardwareKeyboard] 实例由 [ServicesBinding] 持有，作为 [ServicesBinding.keyboard]，也可以方便地通过静态访问器 [HardwareKeyboard.instance] 来获取。

## 事件模型

无论原生平台是什么，Flutter 都使用统一的事件模型（[KeyEvent]）和按键选项（[LogicalKeyboardKey] 和 [PhysicalKeyboardKey]），同时尽量保留平台特有的功能。

[HardwareKeyboard] 保证按键模型是"规整的"：按键事件流由一系列"按键操作序列"组成，一个按键操作序列被定义为按顺序发生的一个 [KeyDownEvent]、零个或多个 [KeyRepeatEvent]，以及一个 [KeyUpEvent]，它们都对应相同的物理按键和逻辑按键。

示例：

- 按住 A 键不放，美式布局：
- KeyDownEvent(physicalKey: keyA, logicalKey: keyA, character: "a")
- KeyRepeatEvent(physicalKey: keyA, logicalKey: keyA, character: "a")
- KeyUpEvent(physicalKey: keyA, logicalKey: keyA)
- 按住 ShiftLeft，敲击 A 键，然后释放 ShiftLeft，美式布局：
- KeyDownEvent(physicalKey: shiftLeft, logicalKey: shiftLeft)
- KeyDownEvent(physicalKey: keyA, logicalKey: keyA, character: "A")
- KeyRepeatEvent(physicalKey: keyA, logicalKey: keyA, character: "A")
- KeyUpEvent(physicalKey: keyA, logicalKey: keyA)
- KeyUpEvent(physicalKey: shiftLeft, logicalKey: shiftLeft)
- 敲击 Q 键，法语布局：
- KeyDownEvent(physicalKey: keyA, logicalKey: keyQ, character: "q")
- KeyUpEvent(physicalKey: keyA, logicalKey: keyQ)
- 敲击 CapsLock：
- KeyDownEvent(physicalKey: capsLock, logicalKey: capsLock)
- KeyUpEvent(physicalKey: capsLock, logicalKey: capsLock)

Flutter 应用启动时，所有按键都处于释放状态，所有锁定模式都被禁用。发生按键事件时，[HardwareKeyboard] 会先更新自身状态，然后分发回调：[KeyDownEvent] 和 [KeyUpEvent] 会设置或重置按下状态，而 [KeyDownEvent] 还会切换锁定模式。

在平台条件允许的情况下，Flutter 会尝试通过合成事件（[KeyEvent.synthesized]）与键盘状态的真实情况保持同步。这种不同步可能由非空的初始状态，或焦点窗口/应用发生变化引起。例如，如果应用启动时 CapsLock 已启用，那么在第一个按键事件发生之前，会立即分发一个合成的 CapsLock [KeyDownEvent] 和 [KeyUpEvent]。

由此产生的事件流与原生按键事件流并非一一对应。某些原生事件可能被跳过，而某些事件可能是合成产生的，并不对应任何原生事件。合成事件会通过 [KeyEvent.synthesized] 标示出来。

示例：

- Flutter 在 CapsLock 开启的状态下启动，此时首次按下 keyA：
- KeyDownEvent(physicalKey: capsLock, logicalKey: capsLock, synthesized: true)
- KeyUpEvent(physicalKey: capsLock, logicalKey: capsLock, synthesized: true)
- KeyDownEvent(physicalKey: keyA, logicalKey: keyA, character: "a")
- 在按住 ShiftLeft 的过程中失去窗口焦点、释放 shiftLeft，然后重新获得焦点并按下 keyA：
- KeyUpEvent(physicalKey: shiftLeft, logicalKey: shiftLeft, synthesized: true)
- KeyDownEvent(physicalKey: keyA, logicalKey: keyA, character: "a")

Flutter 不区分多个键盘。Flutter 会将所有事件当作来自单一键盘来处理，并尝试解决任何冲突，提供一个规整的按键事件流，这可能会与真实情况有所偏差。

另请参阅：

- [KeyDownEvent]、[KeyRepeatEvent] 和 [KeyUpEvent]，用于描述具体按键事件的类。
- [instance]，此类的单例实例。

## 静态属性

### instance

no setter
提供从 [ServicesBinding] 实例便捷访问当前 [HardwareKeyboard] 单例的方式。

## 实例属性

### isAltPressed

no setter
如果某个逻辑 ALT 修饰键被按下，则返回 true，无论它位于键盘的哪一侧。

某些键盘上出现的 `AltGr` 键，在部分平台（尤其是 Android）上被视为与 [LogicalKeyboardKey.altRight] 相同。在能够区分 `altRight` 和 `altGr` 的平台上，按下 `AltGr` 不会使此处返回 true，需要单独检测。

如果需要知道具体按下的是哪个 alt 键，请使用 [isLogicalKeyPressed]。

### isControlPressed

no setter
如果某个逻辑 CTRL 修饰键被按下，则返回 true，无论它位于键盘的哪一侧。

如果需要知道具体按下的是哪个 control 键，请使用 [isLogicalKeyPressed]。

### isMetaPressed

no setter
如果某个逻辑 META 修饰键被按下，则返回 true，无论它位于键盘的哪一侧。

如果需要知道具体按下的是哪个 meta 键，请使用 [isLogicalKeyPressed]。

### isShiftPressed

no setter
如果某个逻辑 SHIFT 修饰键被按下，则返回 true，无论它位于键盘的哪一侧。

如果需要知道具体按下的是哪个 shift 键，请使用 [isLogicalKeyPressed]。

### lockModesEnabled

no setter
已启用的 [KeyboardLockMode] 集合。

锁定键（如 CapsLock）是一类逻辑按键，在按下时会切换其各自的布尔状态。此类标志通常用作其他按键或事件的修饰符。

如果在按键事件处理程序中调用，返回结果会已经包含该事件带来的影响。

### logicalKeysPressed

no setter
已被按下的 [LogicalKeyboardKey] 集合。

如果在按键事件处理程序中调用，返回结果会已经包含该事件带来的影响。

另请参阅：

- [physicalKeysPressed]，用于判断某个物理按键是否正被按下。

### physicalKeysPressed

no setter
已被按下的 [PhysicalKeyboardKey] 集合。

如果在按键事件处理程序中调用，返回结果会已经包含该事件带来的影响。

另请参阅：

- [logicalKeysPressed]，用于判断某个逻辑按键是否正被按下。

## 实例方法

### addHandler

```dart
void addHandler(KeyEventCallback handler)
```

注册一个监听器，每次发生硬件按键事件时都会被调用。

无论返回值如何，所有已注册的处理程序都会按顺序被调用。返回值表示 Flutter 是否"处理"了该事件。如果任意一个处理程序返回 true，在 add-to-app 场景下，该事件就不会再传播给其他原生组件。

如果某个对象添加了处理程序，就必须在其被销毁之前移除该处理程序。

如果在事件分发过程中调用此方法，新添加的处理程序要等本次分发结束之后才会生效。

另请参阅：

- [removeHandler]，用于移除处理程序。

### clearState

```dart
void clearState()
```

清除所有键盘状态和额外的处理程序。

除了由 [ServicesBinding] 添加的第一个处理程序之外，所有处理程序都会被移除。

测试框架用它来确保测试是隔离且可重复的（hermetic）。

### handleKeyEvent

```dart
bool handleKeyEvent(KeyEvent event)
```

通过记录状态变化并分发给处理程序，来处理一个新的 [KeyEvent]。

如果任意处理程序处理了该事件，则返回 true。

### isLogicalKeyPressed

```dart
bool isLogicalKeyPressed(LogicalKeyboardKey key)
```

根据 [HardwareKeyboard] 的记录，如果给定的 [LogicalKeyboardKey] 正被按下，则返回 true。

### isPhysicalKeyPressed

```dart
bool isPhysicalKeyPressed(PhysicalKeyboardKey key)
```

根据 [HardwareKeyboard] 的记录，如果给定的 [PhysicalKeyboardKey] 正被按下，则返回 true。

### lookUpLayout

```dart
LogicalKeyboardKey? lookUpLayout(PhysicalKeyboardKey physicalKey)
```

返回与给定的、当前被按下的物理按键相对应的逻辑按键。

如果该物理按键当前未被按下，则返回 null。

### removeHandler

```dart
void removeHandler(KeyEventCallback handler)
```

停止在每次发生硬件按键事件时调用给定的监听器。

`handler` 参数必须与 [addHandler] 中使用的处理程序[identical]（完全相同）。如果存在多个匹配项，只会移除第一个。如果没有找到匹配项，则此方法为空操作。

如果在事件分发过程中调用此方法，移除操作要等事件分发结束之后才会生效。

### syncKeyboardState

```dart
Future<void> syncKeyboardState()
```

查询引擎，并根据引擎给出的结果相应地更新 _pressedKeys。框架和引擎都各自维护着一份当前按下按键的状态。在启动和重启相关的一些边界情况下，框架需要重新同步其键盘状态。
</content>
