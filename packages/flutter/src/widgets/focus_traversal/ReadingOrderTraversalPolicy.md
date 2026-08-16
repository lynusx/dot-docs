---
title: ReadingOrderTraversalPolicy
slug: ReadingOrderTraversalPolicy-class
---

按"阅读顺序"遍历焦点顺序。

默认情况下，阅读顺序的遍历先沿阅读方向进行，然后向下，采用以下算法：

1. 找到屏幕上 `top` 值最高的节点矩形。2. 找到所有与该最高矩形的上下边缘所定义的无限水平条带相交的其他节点。3. 从上述发现的节点中，挑选出阅读顺序上最靠前的那个。

它使用外层 [FocusTraversalGroup] 上下文中环境的 [Directionality] 来确定哪个方向是"阅读顺序"。

另请参阅：

- [FocusNode]：关于焦点系统的说明。
- [FocusTraversalGroup]：将组件树层级中位于其下方的 [Focus] 节点分组，并为其施加遍历策略的组件。
- [WidgetOrderTraversalPolicy]：依据组件创建顺序来描述遍历顺序的策略。
- [DirectionalFocusTraversalPolicyMixin]：实现按方向进行焦点遍历的 mixin 类。
- [OrderedTraversalPolicy]：通过 [FocusTraversalOrder] 组件显式描述遍历顺序的策略。

## 构造函数

### new

```dart
ReadingOrderTraversalPolicy({
  TraversalRequestFocusCallback? requestFocusCallback,
})
```

构造一个按"阅读顺序"为组件排序的遍历策略。

{@macro flutter.widgets.FocusTraversalPolicy.requestFocusCallback}

## 静态方法

### sort

```dart
Iterable<FocusNode> sort(Iterable<FocusNode> nodes)
```

将输入的焦点节点按阅读顺序排序。
