---
title: SelectionRegistrarScope
slug: SelectionRegistrarScope-class
---

一个用于为子树承载 [SelectionRegistrar] 的 inherited widget。

使用 [SelectionContainer.maybeOf] 可以从某个上下文中获取该 SelectionRegistrar。

该组件是作为 [SelectionContainer] 的一部分自动创建的，一般不会被直接使用，除非是为了给子树的某一部分禁用选择功能。在这种情况下，可以用 [SelectionContainer.disabled] 包裹该子树。

## 构造函数

### new

```dart
const SelectionRegistrarScope({
  Key? key,
  required SelectionRegistrar? registrar,
  required Widget child,
})
```

创建一个承载 [registrar] 的选择注册器作用域。

### _disabled

```dart
const SelectionRegistrarScope._disabled({required Widget child})
```

创建一个为子树禁用选择功能的选择注册器作用域。

## 实例属性

### registrar

该组件承载的 [SelectionRegistrar]。
