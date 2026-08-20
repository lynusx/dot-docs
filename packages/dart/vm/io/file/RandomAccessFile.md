---
title: RandomAccessFile
slug: RandomAccessFile-class
---

对文件中数据的随机访问。

`RandomAccessFile` 对象通过在 [File] 对象上调用 `open` 方法获得。

`RandomAccessFile` 同时提供异步方法和同步方法。所有异步方法都返回一个 [Future]，而同步方法会直接返回结果，并阻塞当前 isolate 直至结果就绪。

在任意时刻，同一个 `RandomAccessFile` 实例上最多只能有一个异步方法处于待完成状态。如果在已有一个异步方法进行中时又调用了另一个异步方法，将抛出 [FileSystemException]。

如果有异步方法正在等待完成，此时也无法调用任何同步方法，同样会抛出 [FileSystemException]。

## 实例属性

### path

no setter
此随机访问文件所对应底层文件的路径。

## 实例方法

### close

```dart
Future<void> close()
```

关闭该文件。

返回一个 [Future]，在文件关闭后完成。

### closeSync

```dart
void closeSync()
```

同步关闭该文件。

如果操作失败，将抛出 [FileSystemException]。

### flush

```dart
Future<RandomAccessFile> flush()
```

将文件内容刷新到磁盘。

返回一个 `Future<RandomAccessFile>`，在刷新操作完成后以此随机访问文件完成。

### flushSync

```dart
void flushSync()
```

同步将文件内容刷新到磁盘。

如果操作失败，将抛出 [FileSystemException]。

### length

```dart
Future<int> length()
```

获取该文件的长度。

返回一个 `Future<int>`，以文件的字节长度完成。

### lengthSync

```dart
int lengthSync()
```

同步获取该文件的长度。

如果操作失败，将抛出 [FileSystemException]。

### lock

```dart
Future<RandomAccessFile> lock([
  FileLock mode = FileLock.exclusive,
  int start = 0,
  int end = -1,
])
```

锁定该文件或文件的一部分。

默认会获取独占锁，但可通过 [mode] 参数覆盖此默认行为。

锁定该文件从 [start] 到 [end] 的字节范围，其中位置 `end` 处的字节不包含在内。如果未指定任何参数，则锁定整个文件；如果只指定了 `start`，则从字节位置 `start` 开始锁定至文件末尾，无论文件后续增长到多大。也可以显式指定一个超出文件当前长度的 `end` 值。

要获取文件的独占锁，该文件必须以可写方式打开。

如果 [mode] 为 [FileLock.exclusive] 或 [FileLock.shared]，当无法获取锁时会报错。如果 [mode] 为 [FileLock.blockingExclusive] 或 [FileLock.blockingShared]，则只有在成功获取锁后，返回的 [Future] 才会完成。

_注意_，文件锁定在不同平台上的行为略有差异：

在 Linux 和 OS X 上，此功能使用建议性锁（advisory lock），其语义比较特殊：当进程关闭该文件的_任意_一个文件描述符时，与该文件关联的所有锁都会被移除。请注意，这实际上并不能真正锁定对文件的访问；另外，建议性锁是进程级别的，这意味着同一进程中的多个 isolate 可以同时获取同一文件的独占锁。

在 Windows 上，用于加锁和解锁的区域必须一致。否则，解锁时将导致操作系统报错 “The segment is already unlocked”。

在 Windows 上，锁定文件会将该锁与获取锁时所使用的特定文件句柄相关联。如果同一文件（即使在同一进程内）以不同的句柄再次打开，使用新句柄向被锁定区域写入数据的尝试将会失败。为确保加锁后写入操作能够成功，请使用获取该锁的同一个 [RandomAccessFile] 对象来执行后续的写入操作。

### lockSync

```dart
void lockSync([
  FileLock mode = FileLock.exclusive,
  int start = 0,
  int end = -1,
])
```

同步锁定该文件或文件的一部分。

默认会获取独占锁，但可通过 [mode] 参数覆盖此默认行为。

锁定该文件从 [start] 到 [end] 的字节范围，其中位置 `end` 处的字节不包含在内。如果未指定任何参数，则锁定整个文件；如果只指定了 `start`，则从字节位置 `start` 开始锁定至文件末尾，无论文件后续增长到多大。也可以显式指定一个超出文件当前长度的 `end` 值。

要获取文件的独占锁，该文件必须以可写方式打开。

如果 [mode] 为 [FileLock.exclusive] 或 [FileLock.shared]，当无法获取锁时会抛出异常。如果 [mode] 为 [FileLock.blockingExclusive] 或 [FileLock.blockingShared]，则调用只有在成功获取锁后才会返回。

_注意_，文件锁定在不同平台上的行为略有差异：

在 Linux 和 OS X 上，此功能使用建议性锁（advisory lock），其语义比较特殊：当进程关闭该文件的_任意_一个文件描述符时，与该文件关联的所有锁都会被移除。请注意，这实际上并不能真正锁定对文件的访问；另外，建议性锁是进程级别的，这意味着同一进程中的多个 isolate 可以同时获取同一文件的独占锁。

在 Windows 上，用于加锁和解锁的区域必须一致。否则，解锁时将导致操作系统报错 “The segment is already unlocked”。

在 Windows 上，锁定文件会将该锁与获取锁时所使用的特定文件句柄相关联。如果同一文件（即使在同一进程内）以不同的句柄再次打开，使用新句柄向被锁定区域写入数据的尝试将会失败。为确保加锁后写入操作能够成功，请使用获取该锁的同一个 [RandomAccessFile] 对象来执行后续的写入操作。

### position

```dart
Future<int> position()
```

获取该文件当前的字节位置。

返回一个 `Future<int>`，以该位置完成。

### positionSync

```dart
int positionSync()
```

同步获取该文件当前的字节位置。

如果操作失败，将抛出 [FileSystemException]。

### read

```dart
Future<Uint8List> read(int count)
```

从文件中最多读取 [count] 个字节。

返回的字节数可能少于 [count]。例如，当读取超出文件末尾，或从当前没有更多数据的管道读取时，就会出现这种情况。

只有在读取超出文件末尾，或 [count] 为 `0` 时，才会返回空的 [Uint8List]。

### readByte

```dart
Future<int> readByte()
```

从文件中读取一个字节。

返回一个 `Future<int>`，以读取到的字节完成；若已到达文件末尾，则以 -1 完成。

### readByteSync

```dart
int readByteSync()
```

同步从文件中读取单个字节。

如果已到达文件末尾，则返回 -1。

如果操作失败，将抛出 [FileSystemException]。

### readInto

```dart
Future<int> readInto(List<int> buffer, [int start = 0, int? end])
```

将读取到的字节写入一个已有的 [buffer]。

读取字节，并将其写入 [buffer] 中从 [start] 到 [end] 的范围内。[start] 必须为非负数，且不超过 [buffer].length。若省略 [end]，则默认为 [buffer].length；否则 [end] 必须不小于 [start]，且不超过 [buffer].length。

返回读取到的字节数。如果文件中可读取的字节数不足，此值可能小于 `end - start`。

### readIntoSync

```dart
int readIntoSync(List<int> buffer, [int start = 0, int? end])
```

同步读取字节并写入一个已有的 [buffer]。

读取字节，并将其写入 [buffer] 中从 [start] 到 [end] 的范围内。[start] 必须为非负数，且不超过 [buffer].length。若省略 [end]，则默认为 [buffer].length；否则 [end] 必须不小于 [start]，且不超过 [buffer].length。

返回读取到的字节数。如果文件中可读取的字节数不足，此值可能小于 `end - start`。

如果操作失败，将抛出 [FileSystemException]。

### readSync

```dart
Uint8List readSync(int count)
```

同步从文件中最多读取 [count] 个字节。

返回的字节数可能少于 [count]。例如，当读取超出文件末尾，或从当前没有更多数据的管道读取时，就会出现这种情况。

只有在读取超出文件末尾，或 [count] 为 `0` 时，才会返回空的 [Uint8List]。

如果操作失败，将抛出 [FileSystemException]。

### setPosition

```dart
Future<RandomAccessFile> setPosition(int position)
```

设置该文件的字节位置。

返回一个 `Future<RandomAccessFile>`，在位置设置完成后以此随机访问文件完成。

### setPositionSync

```dart
void setPositionSync(int position)
```

同步设置该文件的字节位置。

如果操作失败，将抛出 [FileSystemException]。

### toString

```dart
String toString()
```

返回此随机访问文件的一个人类可读的字符串表示形式。

### truncate

```dart
Future<RandomAccessFile> truncate(int length)
```

将该文件截断（或扩展）为 [length] 字节。

返回一个 `Future<RandomAccessFile>`，在截断操作执行完成后以此随机访问文件完成。

### truncateSync

```dart
void truncateSync(int length)
```

同步将该文件截断（或扩展）为 [length] 字节。

如果操作失败，将抛出 [FileSystemException]。

### unlock

```dart
Future<RandomAccessFile> unlock([int start = 0, int end = -1])
```

解锁该文件或文件的一部分。

解锁该文件从 [start] 到 [end] 的字节范围，其中位置 `end` 处的字节不包含在内。如果未指定任何参数，则解锁整个文件；如果只指定了 `start`，则从字节位置 `start` 开始解锁至文件末尾。

_注意_，文件锁定在不同平台上的行为略有差异：

更多详情请参阅 [lock]。

### unlockSync

```dart
void unlockSync([int start = 0, int end = -1])
```

同步解锁该文件或文件的一部分。

解锁该文件从 [start] 到 [end] 的字节范围，其中位置 `end` 处的字节不包含在内。如果未指定任何参数，则解锁整个文件；如果只指定了 `start`，则从字节位置 `start` 开始解锁至文件末尾。

_注意_，文件锁定在不同平台上的行为略有差异：

更多详情请参阅 [lockSync]。

### writeByte

```dart
Future<RandomAccessFile> writeByte(int value)
```

向文件写入单个字节。

返回一个 `Future<RandomAccessFile>`，在写入完成后以此随机访问文件完成。

### writeByteSync

```dart
int writeByteSync(int value)
```

同步向文件写入单个字节。

成功时返回 1。

如果操作失败，将抛出 [FileSystemException]。

### writeFrom

```dart
Future<RandomAccessFile> writeFrom(
  List<int> buffer, [
  int start = 0,
  int? end,
])
```

将 [buffer] 中的数据写入文件。

会读取 [buffer] 中从索引 [start] 到索引 [end] 的部分。[start] 必须为非负数，且不超过 [buffer].length。若省略 [end]，则默认为 [buffer].length；否则 [end] 必须不小于 [start]，且不超过 [buffer].length。

返回一个 `Future<RandomAccessFile>`，在写入完成后以此 [RandomAccessFile] 完成。

### writeFromSync

```dart
void writeFromSync(List<int> buffer, [int start = 0, int? end])
```

同步将 [buffer] 中的数据写入文件。

会读取 [buffer] 中从索引 [start] 到索引 [end] 的部分。[start] 必须为非负数，且不超过 [buffer].length。若省略 [end]，则默认为 [buffer].length；否则 [end] 必须不小于 [start]，且不超过 [buffer].length。

如果操作失败，将抛出 [FileSystemException]。

### writeString

```dart
Future<RandomAccessFile> writeString(
  String string, {
  Encoding encoding = utf8,
})
```

使用给定的 [Encoding] 将字符串写入文件。

返回一个 `Future<RandomAccessFile>`，在写入完成后以此随机访问文件完成。

### writeStringSync

```dart
void writeStringSync(String string, {Encoding encoding = utf8})
```

使用给定的 [Encoding] 同步将单个字符串写入文件。

如果操作失败，将抛出 [FileSystemException]。
