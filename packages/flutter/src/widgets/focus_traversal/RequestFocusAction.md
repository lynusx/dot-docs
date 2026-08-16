---
title: RequestFocusAction
slug: RequestFocusAction-class
---

一个 [Action]，向其在 [RequestFocusIntent] 中获得的节点请求焦点。

可以像下面这样调用 [Action.invoke]，使用该 action 为特定节点请求焦点：

```dart
Actions.invoke(context, RequestFocusIntent(focusNode));
```

其中 `focusNode` 是将要请求焦点的节点。

以这种方式请求焦点与直接调用 [FocusNode.requestFocus] 的区别在于：它会使用与 [RequestFocusIntent] 关联、且注册在最近的 [Actions] 组件中的 [Action] 来发出请求，而不是直接请求焦点。这使得该 action 可以附带额外的副作用，例如日志记录，或撤销/重做功能。

[RequestFocusAction] 类是 [WidgetsApp] 中与 [RequestFocusIntent] 关联的默认 action，它会请求焦点。你可以通过自己的 [Actions] 组件重新定义关联的 action。

关于焦点遍历的更多信息，参见 [FocusTraversalPolicy]。
