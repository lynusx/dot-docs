---
title: debugCheckHasMaterialLocalizations
slug: debugCheckHasMaterialLocalizations-function
---

```dart
bool debugCheckHasMaterialLocalizations(BuildContext context)
```

断言给定的 context 拥有一个包含 [MaterialLocalizations] 委托的 [Localizations] 祖先节点。

许多 Material Design 组件用它来确保自己只在能够访问本地化（localizations）资源的上下文中使用。

要调用此函数，请使用以下模式，通常在相关 Widget 的 build 方法中：

```dart
assert(debugCheckHasMaterialLocalizations(context));
```

请始终将其放在任何提前返回之前，以确保在所有情况下都会检查该不变量。这样可以防止某些错误被隐藏，直到触发特定代码路径才会暴露。

此函数会产生一个副作用：与最近的 [Localizations] 组件建立继承关系（参见 [BuildContext.dependOnInheritedWidgetOfExactType]）。如果调用方之后总会调用 [Localizations.of] 或 [Localizations.localeOf]，这种副作用是没有问题的。

如果断言被禁用，则此函数不执行任何操作，并始终返回 true。
