---
title: TypeMirror
slug: TypeMirror-class
---

A [TypeMirror] reflects a Dart language class, typedef, function type or type variable.

## 实例属性

### hasReflectedType

no setter
Returns true if this mirror reflects dynamic, a non-generic class or typedef, or an instantiated generic class or typedef in the current isolate. Otherwise, returns false.

### isOriginalDeclaration

no setter
Is this the original declaration of this type?

For most classes, they are their own original declaration. For generic classes, however, there is a distinction between the original class declaration, which has unbound type variables, and the instantiations of generic classes, which have bound type variables.

### originalDeclaration

no setter
A mirror on the original declaration of this type.

For most classes, they are their own original declaration. For generic classes, however, there is a distinction between the original class declaration, which has unbound type variables, and the instantiations of generic classes, which have bound type variables.

### reflectedType

no setter
If [:hasReflectedType:] returns true, returns the corresponding [Type]. Otherwise, an [UnsupportedError] is thrown.

### typeArguments

no setter
An immutable list with mirrors for all type arguments for this type.

If the reflectee is an invocation of a generic class, the type arguments are the bindings of its type parameters. If the reflectee is the original declaration of a generic, it has no type arguments and this method returns an empty list. If the reflectee is not generic, then it has no type arguments and this method returns an empty list.

This list preserves the order of declaration of the type variables.

### typeVariables

no setter
An immutable list with mirrors for all type variables for this type.

If this type is a generic declaration or an invocation of a generic declaration, the returned list contains mirrors on the type variables declared in the original declaration. Otherwise, the returned list is empty.

This list preserves the order of declaration of the type variables.

## 实例方法

### isAssignableTo

```dart
bool isAssignableTo(TypeMirror other)
```

Checks the assignability relationship, denoted by `<=>` in the language specification.

This is the type relationship tested on assignment in checked mode.

### isSubtypeOf

```dart
bool isSubtypeOf(TypeMirror other)
```

Checks the subtype relationship, denoted by `<:` in the language specification.

This is the type relationship used in `is` test checks.
