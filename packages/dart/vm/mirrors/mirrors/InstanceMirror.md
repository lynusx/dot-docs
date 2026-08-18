---
title: InstanceMirror
slug: InstanceMirror-class
---

An [InstanceMirror] reflects an instance of a Dart language object.

## 实例属性

### hasReflectee

no setter
Whether [reflectee] will return the instance reflected by this mirror.

This will always be true in the local case (reflecting instances in the same isolate), but only true in the remote case if this mirror reflects a simple value.

A value is simple if one of the following holds:

- the value is [:null:]
- the value is of type [num]
- the value is of type [bool]
- the value is of type [String]

### reflectee

no setter
If the [InstanceMirror] reflects an instance it is meaningful to have a local reference to, we provide access to the actual instance here.

If you access [reflectee] when [hasReflectee] is false, an exception is thrown.

### type

no setter
A mirror on the type of the reflectee.

Returns a mirror on the actual class of the reflectee. The class of the reflectee may differ from the object returned by invoking [runtimeType] on the reflectee.

## 操作符

### ==

```dart
bool operator ==(Object other)
```

Whether this mirror is equal to [other].

The equality holds if and only if

1. [other] is a mirror of the same kind, and 2. either

a. [hasReflectee] is true and so is [:identical(reflectee, other.reflectee):], or

b. the remote objects reflected by this mirror and by [other] are identical.
