---
title: ClosureMirror
slug: ClosureMirror-class
---

A [ClosureMirror] reflects a closure.

A [ClosureMirror] provides the ability to execute its reflectee and introspect its function.

## 实例属性

### function

no setter
A mirror on the function associated with this closure.

The function associated with an implicit closure of a function is that function.

The function associated with an instance of a class that has a [:call:] method is that [:call:] method.

A Dart implementation might choose to create a class for each closure expression, in which case [:function:] would be the same as [:type.declarations[#call]:]. But the Dart language model does not require this. A more typical implementation involves a single closure class for each type signature, where the call method dispatches to a function held in the closure rather the call method directly implementing the closure body. So one cannot rely on closures from distinct closure expressions having distinct classes ([:type:]), but one can rely on them having distinct functions ([:function:]).

## 实例方法

### apply

```dart
InstanceMirror apply(
  List<dynamic> positionalArguments, [
  Map<Symbol, dynamic> namedArguments = const <Symbol, dynamic>{},
])
```

Executes the closure and returns a mirror on the result.

Let _f_ be the closure reflected by this mirror, let _a1, ..., an_ be the elements of [positionalArguments], let _k1, ..., km_ be the identifiers denoted by the elements of [namedArguments].keys, and let _v1, ..., vm_ be the elements of [namedArguments].values.

Then this method will perform the method invocation _f(a1, ..., an, k1: v1, ..., km: vm)_.

If the invocation returns a result _r_, this method returns the result of calling [reflect]\(_r_\).

If the invocation causes a compilation error, the effect is the same as if a non-reflective compilation error had been encountered.

If the invocation throws an exception _e_ (that it does not catch), this method throws _e_.
