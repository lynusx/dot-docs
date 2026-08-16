---
title: ExcludeSemantics
slug: ExcludeSemantics-class
---

一个丢弃其所有后代语义的组件。

当 [excluding] 为 true 时，该组件（及其子树）会被排除在语义树之外。

这可以用来隐藏那些原本会被上报、但只会造成困惑的后代组件。例如，material 库中的 [Chip] 组件会隐藏头像，因为它与 chip 的标签内容重复。

另请参阅：

- [BlockSemantics]，它会丢弃组件树中更靠前的组件的语义。

## 构造函数

### new

```dart
const ExcludeSemantics({Key? key, bool excluding = true, Widget? child})
```

创建一个丢弃其所有后代语义的组件。

## 实例属性

### excluding

该组件是否在语义树中被排除。
