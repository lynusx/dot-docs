---
title: StackTrace
slug: StackTrace-class
---

An interface implemented by all stack trace objects.

A [StackTrace] is intended to convey information to the user about the call sequence that triggered an exception.

These objects are created by the runtime, it is not possible to create them programmatically.

## 构造函数

### fromString

```dart
StackTrace.fromString(String stackTraceString)
```

Create a `StackTrace` object from [stackTraceString].

The created stack trace will have a `toString` method returning `stackTraceString`.

The `stackTraceString` can be a string returned by some other stack trace, or it can be any string at all. If the string doesn't look like a stack trace, code that interprets stack traces is likely to fail, so fake stack traces should be used with care.

## 静态属性

### current
no setter
Returns a representation of the current stack trace.

This is similar to what can be achieved by doing:
```dart
try { throw 0; } catch (_, stack) { return stack; }
```
The getter achieves this without throwing if possible.

### empty
A stack trace object with no information.

This stack trace is used as the default in situations where a stack trace is required, but the user has not supplied one.

## 实例方法

### toString

```dart
String toString()
```

Returns a [String] representation of the stack trace.

The string represents the full stack trace starting from the point where a throw occurred to the top of the current call sequence.

The exact format of the string representation is not final.

