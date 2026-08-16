---
title: NumericFocusOrder
slug: NumericFocusOrder-class
---

可以提供给 [FocusTraversalOrder] 组件，为使用 [OrderedTraversalPolicy] 定义键盘遍历顺序的组件子树指定数字顺序。

{@macro flutter.widgets.FocusOrder.comparable}

另请参阅：

- [FocusTraversalOrder]：为组件子树指定排序方式，供 [OrderedTraversalPolicy] 使用的组件。

## 构造函数

### new

```dart
const NumericFocusOrder(double order)
```

创建一个以数字方式描述焦点遍历顺序的对象。

## 实例属性

### order

用于通过 [FocusTraversalOrder] 为组件子树指定的数字顺序。

决定该组件在一系列组件中的位置，从而定义焦点策略遍历该节点的顺序。

值较小的会先被遍历。
