---
title: DynamicLibrary
slug: DynamicLibrary-class
---

A dynamically loaded native library.

A dynamically loaded library is a mapping from symbols to memory addresses. These memory addresses can be accessed through [lookup].

## 构造函数

### codeAsset

```dart
DynamicLibrary.codeAsset(String assetId)
```

Loads a code asset registered with [assetId] in a build hook.

EXPERIMENAL: Not available yet in Flutter under Dart 3.13.

See [Build hooks](https://dart.dev/tools/hooks) for information about registering code assets.

If the asset is statically linked into the current process or executable, this call can still succeed, but [lookup] only succeeds for symbols available for dynamic lookup, and [close] is not supported.

Calling this function multiple times with the same [assetId] only loads the library once.

### executable

```dart
DynamicLibrary.executable()
```

Creates a [DynamicLibrary] containing all the symbols of the running executable.

This is useful for using dart:ffi with static libraries.

### open

```dart
DynamicLibrary.open(String path)
```

Loads a library file and provides access to its symbols.

The [path] must refer to a native library file which can be successfully loaded.

Calling this function multiple times with the same [path], even across different isolates, only loads the library into the DartVM process once. Multiple loads of the same library file produces [DynamicLibrary] objects which are equal (`==`), but not [identical].

### process

```dart
DynamicLibrary.process()
```

Creates a [DynamicLibrary] holding all global symbols.

Any symbol in a library currently loaded with global visibility (including the executable itself) may be resolved through this library.

## 实例属性

### handle

no setter
The opaque handle to the dynamic library.

Similar to the return value of [dlopen(3)](https://man7.org/linux/man-pages/man3/dlopen.3.html). Can be used as arguments to other functions in the `dlopen` API through FFI calls.

### hashCode

no setter
The hash code for a [DynamicLibrary] only depends on the loaded library.

## 实例方法

### close

```dart
void close()
```

Closes this dynamic library.

After calling [close], this library object can no longer be used for lookups. Further, this information is forwarded to the operating system, which may unload the library if there are no remaining references to it in the current process.

Depending on whether another reference to this library has been opened, pointers and functions previously returned by [lookup] and [DynamicLibraryExtension.lookupFunction] may become invalid as well.

### lookup

```dart
Pointer<T> lookup(String symbolName)
```

Looks up a symbol in the [DynamicLibrary] and returns its address in memory.

Similar to the functionality of the [dlsym(3)](https://man7.org/linux/man-pages/man3/dlsym.3.html) system call.

The symbol must be provided by the dynamic library. To check whether the library provides such symbol, use [providesSymbol].

### providesSymbol

```dart
bool providesSymbol(String symbolName)
```

Checks whether this dynamic library provides a symbol with the given name.

## 操作符

### ==

```dart
bool operator ==(Object other)
```

Dynamic libraries are equal if they load the same library.
