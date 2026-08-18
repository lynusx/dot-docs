---
title: IsolateMirror
slug: IsolateMirror-class
---

An [IsolateMirror] reflects an isolate.

## 实例属性

### debugName

no setter
A unique name used to refer to the isolate in debugging messages.

### isCurrent

no setter
Whether this mirror reflects the currently running isolate.

### rootLibrary

no setter
The root library for the reflected isolate.

## 实例方法

### loadUri

```dart
Future<LibraryMirror> loadUri(Uri uri)
```

Loads the library at the given uri into this isolate.

WARNING: You are strongly encouraged to use Isolate.spawnUri instead when possible. IsolateMirror.loadUri should only be used when synchronous communication or shared state with dynamically loaded code is needed.

If a library with the same canonicalized uri has already been loaded, the existing library will be returned. (The isolate will not load a new copy of the library.)

This behavior is similar to the behavior of an import statement that appears in the root library, except that the import scope of the root library is not changed.

## 操作符

### ==

```dart
bool operator ==(Object other)
```

Whether [other] is an [IsolateMirror] on the same isolate as this mirror.

The equality holds if and only if

1. [other] is a mirror of the same kind, and 2. the isolate being reflected by this mirror is the same isolate being reflected by [other].
