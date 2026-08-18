---
title: ObjectMirror
slug: ObjectMirror-class
---

An [ObjectMirror] is a common superinterface of [InstanceMirror], [ClassMirror], and [LibraryMirror] that represents their shared functionality.

For the purposes of the mirrors library, these types are all object-like, in that they support method invocation and field access. Real Dart objects are represented by the [InstanceMirror] type.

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

Let _o_ be the object reflected by this mirror, let _f_ be the simple name of the getter denoted by [fieldName].

Then this method will perform the getter invocation _o.f_ in a scope that has access to the private members of _o_ (if _o_ is a class or library) or the private members of the class of _o_ (otherwise).

If this mirror is an [InstanceMirror], and [fieldName] denotes an instance method on its reflectee, the result of the invocation is an instance mirror on a closure corresponding to that method.

If this mirror is a [LibraryMirror], and [fieldName] denotes a top-level method in the corresponding library, the result of the invocation is an instance mirror on a closure corresponding to that method.

If this mirror is a [ClassMirror], and [fieldName] denotes a static method in the corresponding class, the result of the invocation is an instance mirror on a closure corresponding to that method.

If the invocation returns a result _r_, this method returns the result of calling [reflect]\(_r_\).

If the invocation causes a compilation error, the effect is the same as if a non-reflective compilation error had been encountered.

If the invocation throws an exception _e_ (that it does not catch), this method throws _e_.

### invoke

```dart
InstanceMirror invoke(
  Symbol memberName,
  List<dynamic> positionalArguments, [
  Map<Symbol, dynamic> namedArguments = const <Symbol, dynamic>{},
])
```

Invokes the named function and returns a mirror on the result.

Let _o_ be the object reflected by this mirror, let _f_ be the simple name of the member denoted by [memberName], let _a1, ..., an_ be the elements of [positionalArguments], let _k1, ..., km_ be the identifiers denoted by the elements of [namedArguments].keys, and let _v1, ..., vm_ be the elements of [namedArguments].values. Then this method will perform the method invocation _o.f(a1, ..., an, k1: v1, ..., km: vm)_ in a scope that has access to the private members of _o_ (if _o_ is a class or library) or the private members of the class of _o_ (otherwise).

If the invocation returns a result _r_, this method returns the result of calling [reflect]\(_r_\).

If the invocation causes a compilation error the effect is the same as if a non-reflective compilation error had been encountered.

If the invocation throws an exception _e_ (that it does not catch), this method throws _e_.

### setField

```dart
InstanceMirror setField(Symbol fieldName, dynamic value)
```

Invokes a setter and returns a mirror on the result.

The setter may be either the implicit setter for a non-final field or a user-defined setter method.

Let _o_ be the object reflected by this mirror, let _f_ be the simple name of the getter denoted by [fieldName], and let _a_ be the object bound to [value].

Then this method will perform the setter invocation _o.f = a_ in a scope that has access to the private members of _o_ (if _o_ is a class or library) or the private members of the class of _o_ (otherwise).

If the invocation returns a result _r_, this method returns the result of calling [reflect]\([value]\).

If the invocation causes a compilation error, the effect is the same as if a non-reflective compilation error had been encountered.

If the invocation throws an exception _e_ (that it does not catch) this method throws _e_.
