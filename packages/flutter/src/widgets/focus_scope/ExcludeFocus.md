---
title: ExcludeFocus
slug: ExcludeFocus-class
---

一个控制其后代是否可获得焦点的组件。

不影响后代上 [Focus.canRequestFocus] 的值。

另请参阅：

- [Focus]，一个用于在组件树中添加和管理 [FocusNode] 的组件。
- [FocusTraversalGroup]，一个将组件分组以进行焦点遍历的组件,也可以通过设置其 `descendantsAreFocusable` 属性以与本组件相同的方式使用。

## 构造函数

### new

```dart
const ExcludeFocus({Key? key, bool excluding = true, required Widget child})
```

[ExcludeFocus] 组件的常量构造函数。

## 实例属性

### child

此 [ExcludeFocus] 的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### excluding

如果为 true,将使此组件的后代不可获得焦点。

默认为 true。

如果在设置为 true 时有后代正处于焦点状态,它们将失去焦点。当 [excluding] 再次设为 false 时,它们不会被重新赋予焦点,不过它们将能够再次接受焦点。

不影响后代上 [FocusNode.canRequestFocus] 的值。

另请参阅：

- [Focus.descendantsAreFocusable],[Focus] 组件上控制焦点组件同一属性的属性。
- [FocusTraversalGroup],一个用于将组件分组并为具有 `descendantsAreFocusable` 参数的组件子树配置焦点遍历策略的组件,以便有条件地阻止子树获得焦点。
