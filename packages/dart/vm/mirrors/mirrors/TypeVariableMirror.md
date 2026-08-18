---
title: TypeVariableMirror
slug: TypeVariableMirror-class
---

A [TypeVariableMirror] represents a type parameter of a generic type.

## 实例属性

### isStatic

no setter
Is the reflectee static?

For the purposes of the mirrors library, type variables are considered non-static.

### upperBound

no setter
A mirror on the type that is the upper bound of this type variable.

## 操作符

### ==

```dart
bool operator ==(Object other)
```

Whether [other] is a [TypeVariableMirror] on the same type variable as this mirror.

The equality holds if and only if

1. [other] is a mirror of the same kind, and 2. [:simpleName == other.simpleName:] and [:owner == other.owner:].
