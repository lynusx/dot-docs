---
title: LibraryDependencyMirror
slug: LibraryDependencyMirror-class
---

A mirror on an import or export declaration.

## 实例属性

### combinators

no setter
Returns the list of show/hide combinators on the import/export declaration.

### isDeferred

no setter
Returns true iff this dependency is a deferred import. Otherwise returns false.

### isExport

no setter
Is `true` if this dependency is an export.

### isImport

no setter
Is `true` if this dependency is an import.

### location

no setter
Returns the source location for this import/export declaration.

### prefix

no setter
Returns the prefix if this is a prefixed import and `null` otherwise.

### sourceLibrary

no setter
Returns the library mirror of the library that imports or exports the [targetLibrary].

### targetLibrary

no setter
Returns the library mirror of the library that is imported or exported, or null if the library is not loaded.

## 实例方法

### loadLibrary

```dart
Future<LibraryMirror> loadLibrary()
```

Returns a future that completes with a library mirror on the library being imported or exported when it is loaded, and initiates a load of that library if it is not loaded.
