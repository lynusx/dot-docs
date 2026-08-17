---
title: Tristate
slug: Tristate-enum
---

语义节点的三态标志。

## 枚举值

### none

此属性不适用于该语义节点。

### isTrue

此属性适用，且其状态为"true"或"开"。

### isFalse

此属性适用，且其状态为"false"或"关"。

## 实例属性

### value

该标志的值。

## 实例方法

### hasConflict

```dart
bool hasConflict(Tristate other)
```

如果两个语义节点都带有此属性，它们之间存在冲突，无法合并。

### merge

```dart
Tristate merge(Tristate other)
```

只有在不存在冲突时，语义节点才会被合并。

### toBoolOrNull

```dart
bool? toBoolOrNull()
```

将一个 Tristate 标志转换为 bool 或 null。
