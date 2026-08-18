---
title: VariableMirror
slug: VariableMirror-class
---

A [VariableMirror] reflects a Dart language variable declaration.

## 实例属性

### isConst

no setter
Returns [:true:] if the reflectee is declared [:const:]. Otherwise returns [:false:].

### isExtensionMember

no setter
Is the reflectee an extension member?

### isExtensionTypeMember

no setter
Is the reflectee an extension type member?

### isFinal

no setter
Returns [:true:] if the reflectee is a final variable. Otherwise returns [:false:].

### isStatic

no setter
Returns [:true:] if the reflectee is a static variable. Otherwise returns [:false:].

For the purposes of the mirror library, top-level variables are implicitly declared static.

### type

no setter
Returns a mirror on the type of the reflectee.

## 操作符

### ==

```dart
bool operator ==(Object other)
```

Whether this mirror is equal to [other].

The equality holds if and only if

1. [other] is a mirror of the same kind, and 2. [:simpleName == other.simpleName:] and [:owner == other.owner:].
