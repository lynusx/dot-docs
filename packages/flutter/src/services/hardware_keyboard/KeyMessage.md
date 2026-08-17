---
title: KeyMessage
slug: KeyMessage-class
---

由原生按键消息转换、组装而成的信息。

此类已被弃用，将来会被移除。目前没有计划提供直接的替代方案，因为一旦 [RawKeyEvent] 及相关 API 被移除，此类也将不再需要。

原生按键消息由物理按下或释放键盘按键产生，在 Flutter 中会被转换为两条不同的事件流：

- [KeyEvent] 流，由 [KeyMessage.events] 表示（推荐使用）。
- [RawKeyEvent] 流，由 [KeyMessage.rawEvent] 表示（旧版，将被弃用）。

[KeyEvent] 流或 [RawKeyEvent] 流单独任意一个，都能完整地描述键盘消息，只不过采用了不同的事件模型。Flutter 目前仍在从旧模型过渡到新模型，因此在过渡完成之前会同时分发这两条事件流。[KeyMessage] 用于把来自同一个原生按键消息的两种模型的事件流片段捆绑在一起，方便传播。

通常，应用要么处理 [KeyMessage.events]，要么处理 [KeyMessage.rawEvent]，二者不会同时处理。例如，处理一个 [KeyMessage]，意味着处理 [KeyMessage.events] 中的每一个事件。

在高级场景中，某个组件需要同时处理这两条事件流。例如，[FocusNode] 有一个分发 [RawKeyEvent] 的 `onKey`，以及一个分发 [KeyEvent] 的 `onKeyEvent`。要处理一个 [KeyMessage]，它会先用 [events] 中的每一个 [KeyEvent] 调用 `onKeyEvent`，然后再用 [rawEvent] 调用 `onKey`。所有回调都会被调用，无论它们的 [KeyEventResult] 是什么。它们的结果会通过 [combineKeyEventResults] 合并为该节点的最终结果。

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

通过提供所有信息来创建一个 [KeyMessage]。

[events] 可能为空。

## 实例属性

### events

从原生按键消息转换而来的 [KeyEvent] 列表。

一条原生按键消息在规整化的事件模型中会被转换为多个 [KeyEvent]。[events] 可能包含零个或任意数量的 [KeyEvent]。

另请参阅：

- [HardwareKeyboard]，描述了规整化事件模型。
- [HardwareKeyboard.addHandler]、[KeyboardListener]、[Focus.onKeyEvent]，[KeyEvent] 常用于这些地方。

### rawEvent

以原始按键事件形式呈现的原生按键消息。

一条原生按键消息以 JSON 形式发送给框架，并以平台特定的形式表示为 [RawKeyEventData]，以平台中立的形式表示为 [RawKeyEvent]。它们的事件流不像 [KeyEvent] 那样规整，但会尽量保留原生信息和结构。

[rawEvent] 字段可能为空，例如当事件转换系统分发孤立的合成事件时。

[rawEvent] 字段未来会被弃用。

另请参阅：

- [RawKeyboard.addListener]、[RawKeyboardListener]、[Focus.onKey]，[RawKeyEvent] 常用于这些地方。
</content>
