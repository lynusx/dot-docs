---
title: LexicalFocusOrder
slug: LexicalFocusOrder-class
---

可以提供给 [FocusTraversalOrder] 组件，使用一个字符串为使用 [OrderedTraversalPolicy] 定义键盘遍历顺序的组件子树指定词法顺序。

排序时使用 Dart 默认的字符串比较方式，与区域设置无关。

{@macro flutter.widgets.FocusOrder.comparable}

另请参阅：

- [FocusTraversalOrder]：为组件子树指定排序方式，供 [OrderedTraversalPolicy] 使用的组件。

## 构造函数

### new

```dart
const LexicalFocusOrder(String order)
```

创建一个以词法方式描述焦点遍历顺序的对象。

## 实例属性

### order

用于通过 [FocusTraversalOrder] 为组件子树指定词法顺序的字符串。

决定该组件在一系列组件中的位置，从而定义焦点策略遍历该节点的顺序。

词法值较小的会先被遍历（例如 'a' 排在 'z' 之前）。
