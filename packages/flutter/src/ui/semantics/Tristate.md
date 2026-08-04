---
title: Tristate
slug: Tristate-enum
---

Tristate flags for a semantics not

## 枚举值

### none
The property is not applicable to this semantics node.

### isTrue
The property is applicable and its state is "true" or "on".

### isFalse
The property is applicable and its state is "false" or "off".

## 实例属性

### value
The value of the flag.

## 实例方法

### hasConflict

```dart
bool hasConflict(Tristate other)
```

If two semantics nodes both have this property, they have conflict and can't be merged.

### merge

```dart
Tristate merge(Tristate other)
```

Semantics nodes will only be merged when they are not in conflict.

### toBoolOrNull

```dart
bool? toBoolOrNull()
```

Convert a Tristate flag to bool or null.

