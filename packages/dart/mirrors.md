---
title: mirrors
slug: mirrors-library
---

Basic reflection in Dart, with support for introspection and dynamic invocation.

_Introspection_ is that subset of reflection by which a running program can examine its own structure. For example, a function that prints out the names of all the members of an arbitrary object.

_Dynamic invocation_ refers the ability to evaluate code that has not been literally specified at compile time, such as calling a method whose name is provided as an argument (because it is looked up in a database, or provided interactively by the user).

## How to interpret this library's documentation

As a rule, the names of Dart declarations are represented using instances of class [Symbol]. Whenever the doc speaks of an object _s_ of class [Symbol] denoting a name, it means the string that was used to construct _s_.

The documentation frequently abuses notation with Dart pseudo-code such as [:o.x(a):], where o and a are defined to be objects; what is actually meant in these cases is [:o'.x(a'):] where _o'_ and _a'_ are Dart variables bound to _o_ and _a_ respectively. Furthermore, _o'_ and _a'_ are assumed to be fresh variables (meaning that they are distinct from any other variables in the program).

Sometimes the documentation refers to _serializable_ objects. An object is serializable across isolates if and only if it is an instance of num, bool, String, a list of objects that are serializable across isolates, or a map with keys and values that are all serializable across isolates.

## Status: Unstable

The dart:mirrors library is unstable and its API might change slightly as a result of user feedback. This library is only supported by the Dart VM and only available on some platforms.

{@category VM}
