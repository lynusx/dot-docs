---
title: RawKeyboard
slug: RawKeyboard-class
---

用于监听原始按键事件的接口。

此类已废弃，未来会被移除。[HardwareKeyboard] 类是它的替代者。

原始按键事件会尽可能透传底层平台按键事件中的信息，因此保真度高，但可移植性低。

[RawKeyboard] 适用于监听原始按键事件以及以按键形式表示的硬件按钮，通常用于游戏及其他把键盘用于文本输入以外用途的应用。

这些按键事件通常只是硬件键盘生成的按键事件，不包括软键盘或输入法编辑器生成的事件。

## 与 [HardwareKeyboard] 的对比

从行为上看，[RawKeyboard] 提供的事件模型不如 [HardwareKeyboard] 统一、规整。例如：

- 按下事件可能没有对应的松开事件与之匹配，反之亦然（此时按下键的集合会被静默更新）。
- 按下事件的逻辑键可能与松开事件的逻辑键不一致。
- 按下事件与重复事件不容易区分（必须手动跟踪）。
- 锁定模式（如 CapsLock）只记录其“启用”状态，无法获取其按下状态。

另请参阅：

- [RawKeyDownEvent] 和 [RawKeyUpEvent]，用于描述具体原始按键事件的类。
- [RawKeyboardListener]，一个监听原始按键事件的组件。
- [SystemChannels.keyEvent]，用于从系统接收事件的底层通道。
- [HardwareKeyboard]，推荐的替代方案。

## 静态属性

### instance

[RawKeyboard] 的共享实例。

## 实例属性

### keyEventHandler

无设置器
原始硬件键盘事件的处理器，如果该处理器返回 true，则会阻止事件继续传播。

此属性只是对 [KeyEventManager.keyMessageHandler] 的一层封装，仅为向后兼容而保留。新代码应使用 [KeyEventManager.keyMessageHandler] 来设置自定义的全局按键事件处理器。设置 [keyEventHandler] 会导致 [KeyEventManager.keyMessageHandler] 被设为一个转换后的处理器。如果 [KeyEventManager.keyMessageHandler] 是由 [FocusManager] 设置的（这是最常见的情况），那么 [keyEventHandler] 的具体值只是一个占位回调，不得被调用。

### keysPressed

无设置器
返回当前已按下的按键集合。

### physicalKeysPressed

无设置器
返回当前已按下的物理键集合。

## 实例方法

### addListener

```dart
void addListener(ValueChanged<RawKeyEvent> listener)
```

注册一个监听器，每当用户按下或释放硬件键盘上的按键时都会调用它。

由于监听器没有办法表明自己对事件做了什么处理，系统会假定监听器不处理该按键事件。这些事件仍会被分发给其他监听器以及 [keyEventHandler]。

大多数应用更倾向于使用焦点系统（参见 [Focus] 和 [FocusManager]）把按键事件接收到当前获得焦点的控件上，而不是使用这种被动监听器。

可以通过 [removeListener] 移除监听器。

### clearKeysPressed

```dart
void clearKeysPressed()
```

清空 [keysPressed] 返回的按键列表。

测试框架用它来确保测试的封闭性（hermetic）。

### handleRawKeyEvent

```dart
bool handleRawKeyEvent(RawKeyEvent event)
```

处理一个新的 [RawKeyEvent]：记录状态变化，并将其派发给监听器。

### lookUpLayout

```dart
LogicalKeyboardKey? lookUpLayout(PhysicalKeyboardKey physicalKey)
```

返回与给定已按下物理键对应的逻辑键。

如果该物理键当前未被按下，返回 null。

### removeListener

```dart
void removeListener(ValueChanged<RawKeyEvent> listener)
```

停止在用户按下或释放硬件键盘按键时调用给定的监听器。

可以通过 [addListener] 添加监听器。
