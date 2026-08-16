---
title: FocusTraversalOrder
slug: FocusTraversalOrder-class
---

一个 inherited widget，描述其子组件子树应按怎样的顺序遍历。

{@macro flutter.widgets.FocusOrder.comparable}

某个组件的顺序，由 [FocusTraversalOrder.of] 针对特定上下文所返回的 [FocusOrder] 决定。

## 构造函数

### new

```dart
const FocusTraversalOrder({
  Key? key,
  required FocusOrder order,
  required Widget child,
})
```

创建一个 inherited widget，用于描述 [child] 子树的焦点顺序。

## 静态方法

### maybeOf

```dart
FocusOrder? maybeOf(BuildContext context)
```

在最近的祖先 [FocusTraversalOrder] 组件中查找 [FocusOrder]。

不会创建重建依赖，因为改变遍历顺序不会改变组件树，因此顺序变化不需要重建任何内容。

如果不存在 [FocusTraversalOrder] 祖先，或该顺序为空值，则返回空值。

### of

```dart
FocusOrder of(BuildContext context)
```

在最近的祖先 [FocusTraversalOrder] 组件中查找 [FocusOrder]。

不会创建重建依赖，因为改变遍历顺序不会改变组件树，因此顺序变化不需要重建任何内容。

如果不存在 [FocusTraversalOrder] 祖先，或该顺序为空值，调试模式下会触发断言，发布模式下会抛出异常。

## 实例属性

### order

该 [FocusTraversalOrder] 下组件后代所使用的顺序。
