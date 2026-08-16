---
title: WidgetOrderTraversalPolicy
slug: WidgetOrderTraversalPolicy-class
---

一个 [FocusTraversalPolicy]，按组件层级顺序遍历焦点顺序。

当所需的顺序是组件在组件层级中被创建的顺序时，使用该策略。

另请参阅：

- [FocusNode]：关于焦点系统的说明。
- [FocusTraversalGroup]：将组件树层级中位于其下方的 [Focus] 节点分组，并为其施加遍历策略的组件。
- [ReadingOrderTraversalPolicy]：按照当前 [Directionality] 下自然的"阅读顺序"来描述遍历顺序的策略。
- [DirectionalFocusTraversalPolicyMixin]：实现按方向进行焦点遍历的 mixin 类。
- [OrderedTraversalPolicy]：通过 [FocusTraversalOrder] 组件显式描述遍历顺序的策略。

## 构造函数

### new

```dart
WidgetOrderTraversalPolicy({
  TraversalRequestFocusCallback? requestFocusCallback,
})
```

构造一个根据组件层级顺序为键盘遍历排序组件的遍历策略。

{@macro flutter.widgets.FocusTraversalPolicy.requestFocusCallback}
