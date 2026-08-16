---
title: KeyedSubtree
slug: KeyedSubtree-class
---

一个构建其子组件的组件。

适用于为一个现有组件附加一个 key。

## 构造函数

### new

```dart
const KeyedSubtree({Key? key, required Widget child})
```

创建一个构建其子组件、同时为其指定一个 key 的组件。

当你希望通过关联一个稳定的 key，在组件在组件树中移动时保留其状态时，这会很有用。

### wrap

```dart
KeyedSubtree.wrap(Widget child, int childIndex)
```

为子组件创建一个 KeyedSubtree，其 key 基于子组件已有的 key 或 childIndex。

## 静态方法

### ensureUniqueKeysForList

```dart
List<Widget> ensureUniqueKeysForList(
  List<Widget> items, {
  int baseIndex = 0,
})
```

将每一项都包裹在一个 KeyedSubtree 中，其 key 基于该项已有的 key，或该项的列表索引与 `baseIndex` 之和。

## 实例属性

### child

该组件在组件树中的下一级组件。

{@macro flutter.widgets.ProxyWidget.child}
