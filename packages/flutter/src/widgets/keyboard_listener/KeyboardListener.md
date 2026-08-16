---
title: KeyboardListener
slug: KeyboardListener-class
---

一个组件，每当用户按下或释放键盘上的某个按键时都会调用一次回调。

[KeyboardListener] 适用于监听按键事件以及以按键形式表示的硬件按钮，通常用于游戏以及其他将键盘用于文本输入之外用途的应用。

对于文本输入，应考虑使用 [EditableText]，它能与屏幕键盘及输入法编辑器（IME）集成。

另请参阅：

- [EditableText]：在文本输入场景中应使用它，而不是该组件。

## 构造函数

### new

```dart
const KeyboardListener({
  Key? key,
  required FocusNode focusNode,
  bool autofocus = false,
  bool includeSemantics = true,
  ValueChanged<KeyEvent>? onKeyEvent,
  required Widget child,
})
```

创建一个接收键盘事件的组件。

对于文本输入，应考虑使用 [EditableText]，它能与屏幕键盘及输入法编辑器（IME）集成。

`key` 是组件的标识符，与键盘无关。参见 [Widget.key]。

## 实例属性

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### child

树中位于该组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### focusNode

控制该组件是否拥有键盘焦点。

### includeSemantics

{@macro flutter.widgets.Focus.includeSemantics}

### onKeyEvent

每当该组件收到键盘事件时调用。
