---
title: ClassMirror
slug: ClassMirror-class
---

A [ClassMirror] reflects a Dart language class.

## 实例属性

### declarations

no setter
Returns an immutable map of the declarations actually given in the class declaration.

This map includes all regular methods, getters, setters, fields, constructors and type variables actually declared in the class. Both static and instance members are included, but no inherited members are included. The map is keyed by the simple names of the declarations.

This does not include inherited members.

### instanceMembers

no setter
Returns a map of the methods, getters and setters of an instance of the class.

The intent is to capture those members that constitute the API of an instance. Hence fields are not included, but the getters and setters implicitly introduced by fields are included. The map includes methods, getters and setters that are inherited as well as those introduced by the class itself.

The map is keyed by the simple names of the members.

### isAbstract

no setter
Is the reflectee abstract?

### isEnum

no setter
Is the reflectee an enum?

### mixin

no setter
The mixin of this class.

If this class is the result of a mixin application of the form S with M, returns a class mirror on M. Otherwise returns a class mirror on the reflectee.

### staticMembers

no setter
Returns a map of the static methods, getters and setters of the class.

The intent is to capture those members that constitute the API of a class. Hence fields are not included, but the getters and setters implicitly introduced by fields are included.

The map is keyed by the simple names of the members.

### superclass

no setter
A mirror on the superclass on the reflectee.

If this type is [:Object:], the superclass will be null.

### superinterfaces

no setter
A list of mirrors on the superinterfaces of the reflectee.

## 实例方法

### isSubclassOf

```dart
bool isSubclassOf(ClassMirror other)
```

Returns whether the class denoted by the receiver is a subclass of the class denoted by the argument.

Note that the subclass relationship is reflexive.

### newInstance

```dart
InstanceMirror newInstance(
  Symbol constructorName,
  List<dynamic> positionalArguments, [
  Map<Symbol, dynamic> namedArguments = const <Symbol, dynamic>{},
])
```

Invokes the named constructor and returns a mirror on the result.

Let _c_ be the class reflected by this mirror, let _a1, ..., an_ be the elements of [positionalArguments], let _k1, ..., km_ be the identifiers denoted by the elements of [namedArguments].keys, and let _v1, ..., vm_ be the elements of [namedArguments].values.

If [constructorName] was created from the empty string, then this method will execute the instance creation expression _new c(a1, ..., an, k1: v1, ..., km: vm)_ in a scope that has access to the private members of _c_.

Otherwise, let _f_ be the simple name of the constructor denoted by [constructorName]. Then this method will execute the instance creation expression _new c.f(a1, ..., an, k1: v1, ..., km: vm)_ in a scope that has access to the private members of _c_.

In either case:

- If the expression evaluates to a result _r_, this method returns the result of calling [reflect]\(_r_\).
- If evaluating the expression causes a compilation error, the effect is the same as if a non-reflective compilation error had been encountered.
- If evaluating the expression throws an exception _e_ (that it does not catch), this method throws _e_.

## 操作符

### ==

```dart
bool operator ==(Object other)
```

Whether this mirror is equal to [other].

The equality holds if and only if

1. [other] is a mirror of the same kind, and 2. This mirror and [other] reflect the same class.

Note that if the reflected class is an invocation of a generic class, 2. implies that the reflected class and [other] have equal type arguments.
