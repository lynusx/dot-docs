---
title: DirectionalFocusAction
slug: DirectionalFocusAction-class
---

一个 [Action]，将焦点移动到关联的 [DirectionalFocusIntent.direction] 所配置方向上的可聚焦节点。

这是与 [DirectionalFocusIntent] 关联的 [Action]，在 [WidgetsApp] 中默认绑定到 [LogicalKeyboardKey.arrowUp]、[LogicalKeyboardKey.arrowDown]、[LogicalKeyboardKey.arrowLeft] 和 [LogicalKeyboardKey.arrowRight] 这几个按键，并各自对应相应的方向。

## 构造函数

### new

```dart
DirectionalFocusAction()
```

创建一个 [DirectionalFocusAction]。

### forTextField

```dart
DirectionalFocusAction.forTextField()
```

创建一个 [DirectionalFocusAction]，忽略 `ignoreTextFields` 字段为 true 的 [DirectionalFocusIntent]。
