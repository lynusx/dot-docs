---
title: RawKeyboardListener
slug: RawKeyboardListener-class
---

一个每当用户按下或释放键盘上的某个键时都会调用回调的组件。

[RawKeyboardListener] 已被弃用，即将被移除。请改用 [KeyboardListener]。

[RawKeyboardListener] 适用于监听原始按键事件，以及以按键形式表示的硬件按钮。通常用于游戏以及其他将键盘用于文本输入以外目的的应用。

对于文本输入，建议使用 [EditableText]，它可以与屏幕键盘以及输入法编辑器（IME）集成。

另请参阅：

- [EditableText]，用于文本输入时应改用此组件，而非此处的组件。
- [KeyboardListener]，一个基于更新的 [HardwareKeyboard] API 的类似组件。

## 构造函数

### new

```dart
const RawKeyboardListener({
  Key? key,
  required FocusNode focusNode,
  bool autofocus = false,
  bool includeSemantics = true,
  ValueChanged<RawKeyEvent>? onKey,
  required Widget child,
})
```

创建一个接收原始键盘事件的组件。

对于文本输入，建议使用 [EditableText]，它可以与屏幕键盘以及输入法编辑器（IME）集成。

## 实例属性

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### child

此组件在组件树中下方的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### focusNode

控制此组件是否拥有键盘焦点。

### includeSemantics

{@macro flutter.widgets.Focus.includeSemantics}

### onKey

每当此组件收到一个原始键盘事件时调用。
