---
title: SelectionRegistrarScope
slug: SelectionRegistrarScope-class
---

An inherited widget to host a [SelectionRegistrar] for the subtree.

Use [SelectionContainer.maybeOf] to get the SelectionRegistrar from a context.

This widget is automatically created as part of [SelectionContainer] and is generally not used directly, except for disabling selection for a part of subtree. In that case, one can wrap the subtree with [SelectionContainer.disabled].

## 构造函数

### new

```dart
const SelectionRegistrarScope({
  Key? key,
  required SelectionRegistrar? registrar,
  required Widget child,
})
```

Creates a selection registrar scope that host the [registrar].

### _disabled

```dart
const SelectionRegistrarScope._disabled({required Widget child})
```

Creates a selection registrar scope that disables selection for the subtree.

## 实例属性

### registrar
The [SelectionRegistrar] hosted by this widget.

