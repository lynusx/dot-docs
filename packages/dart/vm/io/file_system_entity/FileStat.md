---
title: FileStat
slug: FileStat-class
---

The result of calling the POSIX `stat()` function on a file system object.

This is an immutable object, representing the snapshotted values returned by the `stat()` call.

## 静态方法

### stat

```dart
Future<FileStat> stat(String path)
```

Asynchronously calls the operating system's `stat()` function (or equivalent) on [path].

If [path] is a symbolic link then it is resolved and results for the resulting file are returned.

Returns a [Future] which completes with the same results as [statSync].

### statSync

```dart
FileStat statSync(String path)
```

Calls the operating system's `stat()` function (or equivalent) on [path].

If [path] is a symbolic link then it is resolved and results for the resulting file are returned.

Returns a [FileStat] object containing the data returned by `stat()`. If the call fails, returns a [FileStat] object with [FileStat.type] set to [FileSystemEntityType.notFound] and the other fields invalid.

## 实例属性

### accessed

The time of the last access to the data of the file system object.

On Windows platforms, this may have 1 day granularity, and be out of date by an hour.

### changed

The time of the last change to the data or metadata of the file system object.

On Windows platforms, this is instead the file creation time.

### mode

The mode of the file system object.

Permissions are encoded in the lower 16 bits of this number, and can be decoded using the [modeString] getter.

### modified

The time of the last change to the data of the file system object.

### size

The size of the file system object.

### type

The type of the underlying file system object.

[FileSystemEntityType.notFound] if [stat] or [statSync] failed.

## 实例方法

### modeString

```dart
String modeString()
```

The mode value as a human-readable string.

The string is in the format "rwxrwxrwx", reflecting the user, group, and world permissions to read, write, and execute the file system object, with "-" replacing the letter for missing permissions. Extra permission bits may be represented by prepending "(suid)", "(guid)", and/or "(sticky)" to the mode string.
