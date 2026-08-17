---
title: CheckedState
slug: CheckedState-enum
---

某个语义节点的选中状态。

## 枚举值

### none

该语义节点没有选中状态。

### isTrue

该语义节点已被选中。

### isFalse

该语义节点未被选中。

### mixed

该语义节点表示一个处于混合状态的三态复选框。

## 实例属性

### value

该标志的值。

## 实例方法

### hasConflict

```dart
bool hasConflict(CheckedState other)
```

如果两个语义节点都带有选中状态，它们之间存在冲突，无法合并。

### merge

```dart
CheckedState merge(CheckedState other)
```

只有在不存在冲突时，语义节点才会被合并。
