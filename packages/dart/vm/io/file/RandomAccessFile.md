---
title: RandomAccessFile
slug: RandomAccessFile-class
---

Random access to the data in a file.

`RandomAccessFile` objects are obtained by calling the `open` method on a [File] object.

A `RandomAccessFile` has both asynchronous and synchronous methods. The asynchronous methods all return a [Future] whereas the synchronous methods will return the result directly, and block the current isolate until the result is ready.

At most one asynchronous method can be pending on a given `RandomAccessFile` instance at the time. If another asynchronous method is called when one is already in progress, a [FileSystemException] is thrown.

If an asynchronous method is pending, it is also not possible to call any synchronous methods. This will also throw a [FileSystemException].

## 实例属性

### path

no setter
The path of the file underlying this random access file.

## 实例方法

### close

```dart
Future<void> close()
```

Closes the file.

Returns a [Future] that completes when it has been closed.

### closeSync

```dart
void closeSync()
```

Synchronously closes the file.

Throws a [FileSystemException] if the operation fails.

### flush

```dart
Future<RandomAccessFile> flush()
```

Flushes the contents of the file to disk.

Returns a `Future<RandomAccessFile>` that completes with this random access file when the flush operation completes.

### flushSync

```dart
void flushSync()
```

Synchronously flushes the contents of the file to disk.

Throws a [FileSystemException] if the operation fails.

### length

```dart
Future<int> length()
```

Gets the length of the file.

Returns a `Future<int>` that completes with the length in bytes.

### lengthSync

```dart
int lengthSync()
```

Synchronously gets the length of the file.

Throws a [FileSystemException] if the operation fails.

### lock

```dart
Future<RandomAccessFile> lock([
  FileLock mode = FileLock.exclusive,
  int start = 0,
  int end = -1,
])
```

Locks the file or part of the file.

By default an exclusive lock will be obtained, but that can be overridden by the [mode] argument.

Locks the byte range from [start] to [end] of the file, with the byte at position `end` not included. If no arguments are specified, the full file is locked, If only `start` is specified the file is locked from byte position `start` to the end of the file, no matter how large it grows. It is possible to specify an explicit value of `end` which is past the current length of the file.

To obtain an exclusive lock on a file, it must be opened for writing.

If [mode] is [FileLock.exclusive] or [FileLock.shared], an error is signaled if the lock cannot be obtained. If [mode] is [FileLock.blockingExclusive] or [FileLock.blockingShared], the returned [Future] is resolved only when the lock has been obtained.

_NOTE_ file locking does have slight differences in behavior across platforms:

On Linux and OS X this uses advisory locks, which have the surprising semantics that all locks associated with a given file are removed when _any_ file descriptor for that file is closed by the process. Note that this does not actually lock the file for access. Also note that advisory locks are on a process level. This means that several isolates in the same process can obtain an exclusive lock on the same file.

On Windows the regions used for lock and unlock needs to match. If that is not the case unlocking will result in the OS error "The segment is already unlocked".

On Windows, locking a file associates the lock with the specific file handle used to acquire the lock. If the same file is opened again with a different handle (even within the same process), attempts to write to the locked region using the new handle will fail. To ensure successful writes after locking, use the same [RandomAccessFile] object that acquired the lock for subsequent write operations.

### lockSync

```dart
void lockSync([
  FileLock mode = FileLock.exclusive,
  int start = 0,
  int end = -1,
])
```

Synchronously locks the file or part of the file.

By default an exclusive lock will be obtained, but that can be overridden by the [mode] argument.

Locks the byte range from [start] to [end] of the file ,with the byte at position `end` not included. If no arguments are specified, the full file is locked, If only `start` is specified the file is locked from byte position `start` to the end of the file, no matter how large it grows. It is possible to specify an explicit value of `end` which is past the current length of the file.

To obtain an exclusive lock on a file it must be opened for writing.

If [mode] is [FileLock.exclusive] or [FileLock.shared], an exception is thrown if the lock cannot be obtained. If [mode] is [FileLock.blockingExclusive] or [FileLock.blockingShared], the call returns only after the lock has been obtained.

_NOTE_ file locking does have slight differences in behavior across platforms:

On Linux and OS X this uses advisory locks, which have the surprising semantics that all locks associated with a given file are removed when _any_ file descriptor for that file is closed by the process. Note that this does not actually lock the file for access. Also note that advisory locks are on a process level. This means that several isolates in the same process can obtain an exclusive lock on the same file.

On Windows the regions used for lock and unlock needs to match. If that is not the case unlocking will result in the OS error "The segment is already unlocked".

On Windows, locking a file associates the lock with the specific file handle used to acquire the lock. If the same file is opened again with a different handle (even within the same process), attempts to write to the locked region using the new handle will fail. To ensure successful writes after locking, use the same [RandomAccessFile] object that acquired the lock for subsequent write operations.

### position

```dart
Future<int> position()
```

Gets the current byte position in the file.

Returns a `Future<int>` that completes with the position.

### positionSync

```dart
int positionSync()
```

Synchronously gets the current byte position in the file.

Throws a [FileSystemException] if the operation fails.

### read

```dart
Future<Uint8List> read(int count)
```

Reads up to [count] bytes from a file.

May return fewer than [count] bytes. This can happen, for example, when reading past the end of a file or when reading from a pipe that does not currently contain additional data.

An empty [Uint8List] will only be returned when reading past the end of the file or when [count] is `0`.

### readByte

```dart
Future<int> readByte()
```

Reads a byte from the file.

Returns a `Future<int>` that completes with the byte, or with -1 if end-of-file has been reached.

### readByteSync

```dart
int readByteSync()
```

Synchronously reads a single byte from the file.

If end-of-file has been reached -1 is returned.

Throws a [FileSystemException] if the operation fails.

### readInto

```dart
Future<int> readInto(List<int> buffer, [int start = 0, int? end])
```

Reads bytes into an existing [buffer].

Reads bytes and writes them into the range of [buffer] from [start] to [end]. The [start] must be non-negative and no greater than [buffer].length. If [end] is omitted, it defaults to [buffer].length. Otherwise [end] must be no less than [start] and no greater than [buffer].length.

Returns the number of bytes read. This maybe be less than `end - start` if the file doesn't have that many bytes to read.

### readIntoSync

```dart
int readIntoSync(List<int> buffer, [int start = 0, int? end])
```

Synchronously reads into an existing [buffer].

Reads bytes and writes them into the range of [buffer] from [start] to [end]. The [start] must be non-negative and no greater than [buffer].length. If [end] is omitted, it defaults to [buffer].length. Otherwise [end] must be no less than [start] and no greater than [buffer].length.

Returns the number of bytes read. This maybe be less than `end - start` if the file doesn't have that many bytes to read.

Throws a [FileSystemException] if the operation fails.

### readSync

```dart
Uint8List readSync(int count)
```

Synchronously reads up to [count] bytes from a file

May return fewer than [count] bytes. This can happen, for example, when reading past the end of a file or when reading from a pipe that does not currently contain additional data.

An empty [Uint8List] will only be returned when reading past the end of the file or when [count] is `0`.

Throws a [FileSystemException] if the operation fails.

### setPosition

```dart
Future<RandomAccessFile> setPosition(int position)
```

Sets the byte position in the file.

Returns a `Future<RandomAccessFile>` that completes with this random access file when the position has been set.

### setPositionSync

```dart
void setPositionSync(int position)
```

Synchronously sets the byte position in the file.

Throws a [FileSystemException] if the operation fails.

### toString

```dart
String toString()
```

Returns a human-readable string for this random access file.

### truncate

```dart
Future<RandomAccessFile> truncate(int length)
```

Truncates (or extends) the file to [length] bytes.

Returns a `Future<RandomAccessFile>` that completes with this random access file when the truncation has been performed.

### truncateSync

```dart
void truncateSync(int length)
```

Synchronously truncates (or extends) the file to [length] bytes.

Throws a [FileSystemException] if the operation fails.

### unlock

```dart
Future<RandomAccessFile> unlock([int start = 0, int end = -1])
```

Unlocks the file or part of the file.

Unlocks the byte range from [start] to [end] of the file, with the byte at position `end` not included. If no arguments are specified, the full file is unlocked, If only `start` is specified the file is unlocked from byte position `start` to the end of the file.

_NOTE_ file locking does have slight differences in behavior across platforms:

See [lock] for more details.

### unlockSync

```dart
void unlockSync([int start = 0, int end = -1])
```

Synchronously unlocks the file or part of the file.

Unlocks the byte range from [start] to [end] of the file, with the byte at position `end` not included. If no arguments are specified, the full file is unlocked, If only `start` is specified the file is unlocked from byte position `start` to the end of the file.

_NOTE_ file locking does have slight differences in behavior across platforms:

See [lockSync] for more details.

### writeByte

```dart
Future<RandomAccessFile> writeByte(int value)
```

Writes a single byte to the file.

Returns a `Future<RandomAccessFile>` that completes with this random access file when the write completes.

### writeByteSync

```dart
int writeByteSync(int value)
```

Synchronously writes a single byte to the file.

Returns 1 on success.

Throws a [FileSystemException] if the operation fails.

### writeFrom

```dart
Future<RandomAccessFile> writeFrom(
  List<int> buffer, [
  int start = 0,
  int? end,
])
```

Writes from a [buffer] to the file.

Will read the buffer from index [start] to index [end]. The [start] must be non-negative and no greater than [buffer].length. If [end] is omitted, it defaults to [buffer].length. Otherwise [end] must be no less than [start] and no greater than [buffer].length.

Returns a `Future<RandomAccessFile>` that completes with this [RandomAccessFile] when the write completes.

### writeFromSync

```dart
void writeFromSync(List<int> buffer, [int start = 0, int? end])
```

Synchronously writes from a [buffer] to the file.

Will read the buffer from index [start] to index [end]. The [start] must be non-negative and no greater than [buffer].length. If [end] is omitted, it defaults to [buffer].length. Otherwise [end] must be no less than [start] and no greater than [buffer].length.

Throws a [FileSystemException] if the operation fails.

### writeString

```dart
Future<RandomAccessFile> writeString(
  String string, {
  Encoding encoding = utf8,
})
```

Writes a string to the file using the given [Encoding].

Returns a `Future<RandomAccessFile>` that completes with this random access file when the write completes.

### writeStringSync

```dart
void writeStringSync(String string, {Encoding encoding = utf8})
```

Synchronously writes a single string to the file using the given [Encoding].

Throws a [FileSystemException] if the operation fails.
