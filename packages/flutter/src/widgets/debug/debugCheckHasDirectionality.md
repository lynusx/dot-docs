---
title: debugCheckHasDirectionality
slug: debugCheckHasDirectionality-function
---

```dart
bool debugCheckHasDirectionality(
  BuildContext context, {
  String? why,
  String? hint,
  String? alternative,
})
```

断言给定的 context 拥有 [Directionality] 祖先。

由多种组件使用，以确保它们只在合适的上下文中被使用。

要调用此函数，请使用以下模式，通常放在相关 Widget 的 build 方法中：

```dart
assert(debugCheckHasDirectionality(context));
```

为了改善错误消息，可以通过命名参数补充一些细节。

- why：解释为何需要方向信息，例如 "to resolve the 'alignment' argument"（用于解析 'alignment' 参数）。应为描述原因的副词短语。
- hint：解释这种情况可能因何发生，例如 "The default value of the 'alignment' argument of the $runtimeType widget is an AlignmentDirectional value."（$runtimeType 组件的 'alignment' 参数默认值是一个 AlignmentDirectional 值）。应为标点完整的句子。
- alternative：针对具体情况提供额外建议，尤其是提供 Directionality 祖先之外的替代方案。例如 "Alternatively, consider specifying the 'textDirection' argument."（或者，可以考虑指定 'textDirection' 参数）。应为标点完整的句子。

三者均可为 null，此时会被跳过（这是默认行为）。若非空，则会按上述顺序被纳入，并与关于 [Directionality] 的通用建议穿插在一起。

请始终把它放在任何提前返回之前，以确保在所有情况下都会检查该不变量。这可以避免 bug 隐藏起来，直到某条特定代码路径被触发才暴露出来。

若断言被禁用，则此函数什么都不做，始终返回 true。

另请参阅：

- [debugCheckHasDirectionality]，一个类似但更通用的绘图库层面的函数。
