---
title: debugCheckHasMaterial
slug: debugCheckHasMaterial-function
---

```dart
bool debugCheckHasMaterial(BuildContext context)
```

断言给定的 context 在最近的 [LookupBoundary] 内拥有一个 [Material] 祖先节点。

许多 Material Design 组件用它来确保自己只在能够将墨迹绘制到某个 material 上的上下文中使用。

要调用此函数，请使用以下模式，通常在相关 Widget 的 build 方法中：

```dart
assert(debugCheckHasMaterial(context));
```

请始终将其放在任何提前返回之前，以确保在所有情况下都会检查该不变量。这样可以防止某些错误被隐藏，直到触发特定代码路径才会暴露。

此方法可能开销较大（它会遍历 element 树）。

如果断言被禁用，则此函数不执行任何操作，并始终返回 true。
