---
title: DirectionalFocusIntent
slug: DirectionalFocusIntent-class
---

一个 [Intent]，表示移动到给定 [direction] 方向上的下一个可聚焦节点。

这是在 [WidgetsApp] 中默认绑定到 [LogicalKeyboardKey.arrowUp]、[LogicalKeyboardKey.arrowDown]、[LogicalKeyboardKey.arrowLeft] 和 [LogicalKeyboardKey.arrowRight] 这几个按键的 [Intent]，并各自对应相应的方向。

关于焦点遍历的更多信息，参见 [FocusTraversalPolicy]。

## 构造函数

### new

```dart
const DirectionalFocusIntent(
  TraversalDirection direction, {
  bool ignoreTextFields = true,
})
```

创建一个用于将焦点沿给定 [direction] 方向移动的 intent。

## 实例属性

### direction

当关联的 [DirectionalFocusAction] 被调用时，用于查找下一个可聚焦节点的方向。

### ignoreTextFields

如果为 true，当接收按键的焦点节点是文本输入框时，方向性的焦点操作将不会在该文本输入框内发生。

默认为 true。
