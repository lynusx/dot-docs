---
title: ObjectMirror
slug: ObjectMirror-class
---

An [ObjectMirror] is a common superinterface of [InstanceMirror], [ClassMirror], and [LibraryMirror] that represents their shared functionality.

For the purposes of the mirrors library, these types are all object-like, in that they support method invocation and field access.  Real Dart objects are represented by the [InstanceMirror] type.

See [InstanceMirror], [ClassMirror], and [LibraryMirror].

## 实例方法

### delegate

```dart
delegate(Invocation invocation)
```

Performs [invocation] on the reflectee of this [ObjectMirror].

Equivalent to

if (invocation.isGetter) { return this.getField(invocation.memberName).reflectee; } else if (invocation.isSetter) { return this.setField(invocation.memberName, invocation.positionalArguments[0]).reflectee; } else { return this.invoke(invocation.memberName, invocation.positionalArguments, invocation.namedArguments).reflectee; }

### getField

```dart
InstanceMirror getField(Symbol fieldName)
```

Invokes a getter and returns a mirror on the result.

The getter can be the implicit getter for a field or a user-defined getter method.

Let *o* be the object reflected by this mirror, let *f* be the simple name of the getter denoted by [fieldName].

Then this method will perform the getter invocation *o.f* in a scope that has access to the private members of *o* (if *o* is a class or library) or the private members of the class of *o* (otherwise).

If this mirror is an [InstanceMirror], and [fieldName] denotes an instance method on its reflectee, the result of the invocation is an instance mirror on a closure corresponding to that method.

If this mirror is a [LibraryMirror], and [fieldName] denotes a top-level method in the corresponding library, the result of the invocation is an instance mirror on a closure corresponding to that method.

If this mirror is a [ClassMirror], and [fieldName] denotes a static method in the corresponding class, the result of the invocation is an instance mirror on a closure corresponding to that method.

If the invocation returns a result *r*, this method returns the result of calling [reflect]\(*r*\).

If the invocation causes a compilation error, the effect is the same as if a non-reflective compilation error had been encountered.

If the invocation throws an exception *e* (that it does not catch), this method throws *e*.

### invoke

```dart
InstanceMirror invoke(
  Symbol memberName,
  List<dynamic> positionalArguments, [
  Map<Symbol, dynamic> namedArguments = const <Symbol, dynamic>{},
])
```

Invokes the named function and returns a mirror on the result.

Let *o* be the object reflected by this mirror, let *f* be the simple name of the member denoted by [memberName], let *a1, ..., an* be the elements of [positionalArguments], let *k1, ..., km* be the identifiers denoted by the elements of [namedArguments].keys, and let *v1, ..., vm* be the elements of [namedArguments].values. Then this method will perform the method invocation *o.f(a1, ..., an, k1: v1, ..., km: vm)* in a scope that has access to the private members of *o* (if *o* is a class or library) or the private members of the class of *o* (otherwise).

If the invocation returns a result *r*, this method returns the result of calling [reflect]\(*r*\).

If the invocation causes a compilation error the effect is the same as if a non-reflective compilation error had been encountered.

If the invocation throws an exception *e* (that it does not catch), this method throws *e*.

### setField

```dart
InstanceMirror setField(Symbol fieldName, dynamic value)
```

Invokes a setter and returns a mirror on the result.

The setter may be either the implicit setter for a non-final field or a user-defined setter method.

Let *o* be the object reflected by this mirror, let *f* be the simple name of the getter denoted by [fieldName], and let *a* be the object bound to [value].

Then this method will perform the setter invocation *o.f = a* in a scope that has access to the private members of *o* (if *o* is a class or library) or the private members of the class of *o* (otherwise).

If the invocation returns a result *r*, this method returns the result of calling [reflect]\([value]\).

If the invocation causes a compilation error, the effect is the same as if a non-reflective compilation error had been encountered.

If the invocation throws an exception *e* (that it does not catch) this method throws *e*.

