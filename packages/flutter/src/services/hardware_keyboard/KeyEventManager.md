---
title: KeyEventManager
slug: KeyEventManager-class
---

一个单例类，负责处理来自平台的按键消息，并相应地分发转换后的消息。

此类已被弃用，将来会被移除。目前没有计划提供直接的替代方案，因为一旦 [RawKeyEvent] 及相关 API 被移除，此类也将不再需要。

[KeyEventManager] 通过 [handleKeyData] 和 [handleRawKeyMessage] 接收来自平台的按键消息，将转换后的事件发送给 [HardwareKeyboard] 和 [RawKeyboard] 用于记录保存，然后把 [KeyMessage] 分发给全局消息处理程序 [keyMessageHandler]。

[KeyEventManager] 通常由 [ServicesBinding] 创建、持有和调用。

## 关于嵌入层实现

目前，Flutter 有两套按键事件 API 通道在并行运行。

- "硬件按键事件"通道从 "flutter/keydata" 消息通道（嵌入层 API `FlutterEngineSendKeyEvent`）接收消息，并把 [KeyEvent] 分发给 [HardwareKeyboard] 以及 [Focus.onKeyEvent] 等一些方法。
- 已弃用的"原始按键事件"通道从 "flutter/keyevent" 消息通道（[SystemChannels.keyEvent]）接收消息，并把 [RawKeyEvent] 分发给 [RawKeyboard]、[Focus.onKey] 及类似方法。这条通道未来会被移除。

[KeyEventManager] 解决了各键盘实现之间的跨平台兼容性问题，因为一些旧版平台可能尚未实现新的按键数据 API，每次按键消息只会发送原始按键数据。[KeyEventManager] 通过检测应用启动时最先收到的是来自平台通道 "flutter/keyevent" 的消息，还是来自 "flutter/keydata" 的消息（或反之），来识别平台的支持情况。

- 如果最先收到的是 "flutter/keydata" 消息，则该平台被视为现代平台。硬件按键事件会被存储起来，只有在收到原始按键消息时才会分发。
- 如果最先收到的是 "flutter/keyevent" 消息，则该平台被视为旧版平台。原始按键事件会被尽力转换为硬件按键事件。此时不再期望收到来自 "flutter/keydata" 的任何消息。此行为已被弃用，未来会被移除。

因此，要正确实现一个支持 `FlutterEngineSendKeyEvent` 的平台，该平台必须确保在应用启动时，`FlutterEngineSendKeyEvent` 会在向 "flutter/keyevent" 发送消息之前先被调用，并且每个物理按键事件都要以一条 "flutter/keyevent" 消息结束。

## 构造函数

### new

```dart
KeyEventManager(HardwareKeyboard _hardwareKeyboard, RawKeyboard _rawKeyboard)
```

创建一个实例。

此方法通常只由 [ServicesBinding] 调用。

## 实例属性

### keyMessageHandler

处理所有发送给 Flutter 的按键事件的全局入口。

此处理程序已被弃用，将来会被移除。请改用 [HardwareKeyboard.addHandler]/[HardwareKeyboard.removeHandler]。

典型应用使用 [WidgetsBinding]，此时该字段会在启动时由焦点系统（参见 `FocusManager`）设置为一个函数，用于把收到的事件分发给焦点系统，包括 `FocusNode.onKey`、`FocusNode.onKeyEvent` 和 `Shortcuts`。在这种情况下，应用不需要读取、赋值或调用此值。

对于高级用法，应用可以对此回调进行"补丁"（patch）。详情见下文。

## 处理程序与事件结果

大致来说，Flutter 会按以下几个阶段处理每个原生按键事件：

1. 平台侧的预过滤，有时用于 IME。2. 按键事件系统。3. 文本输入系统。4. 其他原生组件（可能不属于 Flutter）。

每个阶段最终都会得出一个称为"事件结果"的布尔值。如果结果为 true，则表示该阶段*处理了*此事件，并阻止该事件继续传播到下一个阶段。这种机制使得诸如 "Ctrl-C" 这样的快捷键不会在文本框中生成字符 "C"，也使得未被任何组件处理的快捷键可以触发特殊提示（比如 macOS 上的 "bonk" 提示音）。

在第二阶段，即所谓的"按键事件系统"中，事件会被分发给多个目标：[RawKeyboard] 的监听器、[HardwareKeyboard] 的处理程序，以及 [keyMessageHandler]。无论处理程序的结果如何，所有目标始终都会收到该事件。如果任何一个处理程序的结果为 true，则第二阶段的总体结果为 true，事件传播随之停止。

另请参阅：

- [RawKeyboard.addListener]，用于添加一个原始键盘监听器。
- [RawKeyboardListener]，也是通过添加原始键盘监听器来实现的。
- [HardwareKeyboard.addHandler]，用于添加一个硬件键盘处理程序。

## 高级用法：手动赋值或打补丁

如果你没有使用焦点系统来管理焦点，请把此属性设为一个 [KeyMessageHandler]，当平台上的传播不应继续时返回 true。如果此字段为 null，按键事件将被视为未被 Flutter 处理，结果为 "false"。

即使你正在使用焦点系统，你也可能想做超出焦点系统所允许范围的事情。这种情况下，你可以*打补丁*到 [keyMessageHandler]：把它设为一个回调，在其中执行你自己的任务，并在中间（或完全不）调用原始的回调。

对 [keyMessageHandler] 打补丁是不可逆的。你应始终假定其他组件可能在你之前和之后都对它打了补丁。这意味着你可能需要编写自己的全局通知管理器，供其他组件添加和移除回调。

在 `FocusManager` 已经赋值其回调之前，你不应对 [keyMessageHandler] 打补丁。在组件生命周期的任意时刻（例如 `initState`），或调用 `WidgetManager.instance` 之后，都可以确保这一点已经完成。

{@tool dartpad}
此示例展示了如何通过对 [keyMessageHandler] 打补丁，来处理未被任何焦点处理程序（例如 `Shortcuts`）处理的按键事件。

该应用会打印出所有未被应用主体处理的按键事件。试着在第一个文本框中输入一些内容——这些按键不会被 `Shortcuts` 处理，会被发送给兜底处理程序并打印出来。现在再试试一些文本快捷键，比如 Ctrl+A。KeyA 的按下会被作为快捷键处理，因此不会被发送给兜底处理程序，也就不会被打印出来。

关键组件是 `FallbackKeyEventRegistrar`，这是一个用于实现可逆补丁的必要类。`FallbackFocus` 和 `FallbackFocusNode` 也很有用，可用来识别组件树的结构。`FallbackDemo` 就是在应用中使用它们的一个示例。

** See code in examples/api/lib/widgets/hardware_keyboard/key_event_manager.0.dart **
{@end-tool}

另请参阅：

- [HardwareKeyboard.addHandler]，接受多个全局处理程序来处理 [KeyEvent]

## 实例方法

### clearState

```dart
void clearState()
```

重置已推断出的平台传输模式及相关状态。

此方法仅用于单元测试。在发布模式下，此方法为空操作。

### handleKeyData

```dart
bool handleKeyData(ui.KeyData data)
```

把按键数据分发给全局和叶子监听器。

此方法是全局 `onKeyData` API 的处理程序。

此处理程序已被弃用，将来会被移除。请改用 [HardwareKeyboard.addHandler]。

### handleRawKeyMessage

```dart
Future<Map<String, dynamic>> handleRawKeyMessage(dynamic message)
```

处理一条原始按键消息。

此方法是 [SystemChannels.keyEvent] 的处理程序，用于处理原生按键消息的 JSON 形式，并返回该通道的响应。

此处理程序已被弃用，将来会被移除。请改用 [HardwareKeyboard.addHandler]。
</content>
