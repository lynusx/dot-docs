---
title: MirrorSystem
slug: MirrorSystem-class
---

A [MirrorSystem] is the main interface used to reflect on a set of associated libraries.

At runtime each running isolate has a distinct [MirrorSystem].

It is also possible to have a [MirrorSystem] which represents a set of libraries which are not running -- perhaps at compile-time. In this case, all available reflective functionality would be supported, but runtime functionality (such as invoking a function or inspecting the contents of a variable) would fail dynamically.

## 静态方法

### getName

```dart
String getName(Symbol symbol)
```

Returns the name of [symbol].

### getSymbol

```dart
Symbol getSymbol(String name, [LibraryMirror? library])
```

Returns a symbol for [name].

If [library] is not a [LibraryMirror] or if [name] is a private identifier and [library] is `null`, throws an [ArgumentError]. If [name] is a private identifier, the symbol returned is with respect to [library].

The following text is non-normative:

Using this method may result in larger output. If possible, use the const constructor of [Symbol] or symbol literals.

## 实例属性

### dynamicType

no setter
A mirror on the [:dynamic:] type.

### isolate

no setter
A mirror on the isolate associated with this [MirrorSystem].

This may be null if this mirror system is not running.

### libraries

no setter
All libraries known to the mirror system, indexed by their URI.

Returns an unmodifiable map of the libraries with [LibraryMirror.uri] as keys.

For a runtime mirror system, only libraries which are currently loaded are included, and repeated calls of this method may return different maps as libraries are loaded.

### neverType

no setter
A mirror on the [:Never:] type.

### voidType

no setter
A mirror on the [:void:] type.

## 实例方法

### findLibrary

```dart
LibraryMirror findLibrary(Symbol libraryName)
```

Returns the unique library named [libraryName] if it exists.

If no unique library exists, an error is thrown.
