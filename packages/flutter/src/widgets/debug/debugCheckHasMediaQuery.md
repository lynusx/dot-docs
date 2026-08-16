---
title: debugCheckHasMediaQuery
slug: debugCheckHasMediaQuery-function
---

```dart
bool debugCheckHasMediaQuery(BuildContext context)
```

断言给定的 context 拥有 [MediaQuery] 祖先。

由多种组件使用，以确保它们只在合适的上下文中被使用。

要调用此函数，请使用以下模式，通常放在相关 Widget 的 build 方法中：

```dart
assert(debugCheckHasMediaQuery(context));
```

请始终把它放在任何提前返回之前，以确保在所有情况下都会检查该不变量。这可以避免 bug 隐藏起来，直到某条特定代码路径被触发才暴露出来。

若断言被禁用，则此函数什么都不做，始终返回 true。
