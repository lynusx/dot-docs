---
title: CheckedState
slug: CheckedState-enum
---

Checked state of a semantics node.

## 枚举值

### none
The semantics node does not have a check state.

### isTrue
The semantics node is checked.

### isFalse
The semantics node is not checked.

### mixed
The semantics node represents a tristate checkbox in a mixed state.

## 实例属性

### value
The value of the flag.

## 实例方法

### hasConflict

```dart
bool hasConflict(CheckedState other)
```

If two semantics nodes both have check state, they have conflict and can't be merged.

### merge

```dart
CheckedState merge(CheckedState other)
```

Semantics nodes will only be merged when they are not in conflict.

