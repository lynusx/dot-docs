---
title: LibraryMirror
slug: LibraryMirror-class
---

A [LibraryMirror] reflects a Dart language library, providing access to the variables, functions, and classes of the library.

## 实例属性

### declarations

no setter
Returns an immutable map of the declarations actually given in the library.

This map includes all regular methods, getters, setters, fields, classes and typedefs actually declared in the library. The map is keyed by the simple names of the declarations.

### libraryDependencies

no setter
Returns a list of the imports and exports in this library;

### uri

no setter
The absolute uri of the library.

## 操作符

### ==

```dart
bool operator ==(Object other)
```

Whether this mirror is equal to [other].

The equality holds if and only if

1. [other] is a mirror of the same kind, and 2. The library being reflected by this mirror and the library being reflected by [other] are the same library in the same isolate.
