---
title: OrderedTraversalPolicy
slug: OrderedTraversalPolicy-class
---

一个 [FocusTraversalPolicy]，按照存在于最近的祖先 [FocusTraversalOrder] 组件中的显式顺序对节点排序。

{@macro flutter.widgets.FocusOrder.comparable}

{@tool dartpad}
本示例展示了如何为组件指定遍历顺序。在该示例中，焦点顺序从右下角（"One" 按钮）到左上角（"Six" 按钮）。

** See code in examples/api/lib/widgets/focus_traversal/ordered_traversal_policy.0.dart **
{@end-tool}

另请参阅：

- [FocusTraversalGroup]：将组件树层级中位于其下方的 [Focus] 节点分组，并为其施加遍历策略的组件。
- [WidgetOrderTraversalPolicy]：依据组件创建顺序来描述遍历顺序的策略。
- [ReadingOrderTraversalPolicy]：按照当前 [Directionality] 下自然的"阅读顺序"来描述遍历顺序的策略。
- [NumericFocusOrder]：为 [FocusTraversalOrder] 组件指定数字遍历顺序的焦点排序方式。
- [LexicalFocusOrder]：为 [FocusTraversalOrder] 组件指定基于字符串词法顺序的焦点排序方式。
- [FocusOrder]：所有类型焦点遍历排序方式的抽象基类。

## 构造函数

### new

```dart
OrderedTraversalPolicy({
  FocusTraversalPolicy? secondary,
  TraversalRequestFocusCallback? requestFocusCallback,
})
```

构造一个根据显式顺序为键盘遍历排序组件的遍历策略。

如果 [secondary] 为空值，将默认使用 [ReadingOrderTraversalPolicy]。

## 实例属性

### secondary

当某个节点没有指定顺序、或多个节点的顺序相同时所使用的策略。

如果未设置，默认使用 [ReadingOrderTraversalPolicy]。

该策略决定了顺序相同（包括未指定顺序）的节点之间的次要排序方式。

未指定顺序的节点将排在具有显式顺序的节点之后。
