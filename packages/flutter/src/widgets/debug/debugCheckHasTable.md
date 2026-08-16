---
title: debugCheckHasTable
slug: debugCheckHasTable-function
---

```dart
bool debugCheckHasTable(BuildContext context)
```

断言给定的 context 拥有 [Table] 祖先。

由 [TableRowInkWell] 使用，以确保它只在合适的上下文中被使用。

要调用此函数，请使用以下模式，通常放在相关 Widget 的 build 方法中：

```dart
assert(debugCheckHasTable(context));
```

请始终把它放在任何提前返回之前，以确保在所有情况下都会检查该不变量。这可以避免 bug 隐藏起来，直到某条特定代码路径被触发才暴露出来。

这个方法可能开销较大（它会遍历元素树）。

若断言被禁用，则此函数什么都不做，始终返回 true。
