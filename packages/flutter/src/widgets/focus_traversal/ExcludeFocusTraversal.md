---
title: ExcludeFocusTraversal
slug: ExcludeFocusTraversal-class
---

一个用于控制其后代组件是否可遍历的组件。

不会影响后代组件 [FocusNode.skipTraversal] 的值。

另请参阅：

- [Focus]：用于在组件树中添加和管理 [FocusNode] 的组件。
- [ExcludeFocus]：使其后代组件不可聚焦的组件。
- [FocusTraversalGroup]：将组件分组以进行焦点遍历的组件，也可以通过设置其 `descendantsAreFocusable` 属性，以与本组件相同的方式使用。

## 构造函数

### new

```dart
const ExcludeFocusTraversal({
  Key? key,
  bool excluding = true,
  required Widget child,
})
```

[ExcludeFocusTraversal] 组件的 const 构造函数。

## 实例属性

### child

该 [ExcludeFocusTraversal] 的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### excluding

如果为 true，将使该组件的后代不可遍历。

默认为 true。

不会影响后代组件 [FocusNode.skipTraversal] 的值。

另请参阅：

- [Focus.descendantsAreTraversable]：[Focus] 组件中用于为焦点组件控制这一相同属性的属性。
- [FocusTraversalGroup]：用于为组件子树分组并配置焦点遍历策略的组件，它有一个 `descendantsAreFocusable` 参数，可以有条件地阻止某个子树获得焦点。
