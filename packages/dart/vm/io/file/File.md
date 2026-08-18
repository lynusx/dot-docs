---
title: File
slug: File-class
---

A reference to a file on the file system.

A `File` holds a [path] on which operations can be performed. You can get the parent directory of the file using [parent], a property inherited from [FileSystemEntity].

Create a new `File` object with a pathname to access the specified file on the file system from your program.

```dart
var myFile = File('file.txt');
```

The `File` class contains methods for manipulating files and their contents. Using methods in this class, you can open and close files, read to and write from them, create and delete them, and check for their existence.

When reading or writing a file, you can use streams (with [openRead]), random access operations (with [open]), or convenience methods such as [readAsString],

Most methods in this class occur in synchronous and asynchronous pairs, for example, [readAsString] and [readAsStringSync]. Unless you have a specific reason for using the synchronous version of a method, prefer the asynchronous version to avoid blocking your program.

## If path is a link

If [path] is a symbolic link, rather than a file, then the methods of `File` operate on the ultimate target of the link, except for [delete] and [deleteSync], which operate on the link.

## Read from a file

The following code sample reads the entire contents from a file as a string using the asynchronous [readAsString] method:

```dart
import 'dart:async';
import 'dart:io';

void main() {
  File('file.txt').readAsString().then((String contents) {
    print(contents);
  });
}
```

A more flexible and useful way to read a file is with a [Stream]. Open the file with [openRead], which returns a stream that provides the data in the file as chunks of bytes. Read the stream to process the file contents when available. You can use various transformers in succession to manipulate the file content into the required format, or to prepare it for output.

You might want to use a stream to read large files, to manipulate the data with transformers, or for compatibility with another API, such as [WebSocket]s.

```dart
import 'dart:io';
import 'dart:convert';
import 'dart:async';

void main() async {
  final file = File('file.txt');
  Stream<String> lines = file.openRead()
    .transform(utf8.decoder)       // Decode bytes to UTF-8.
    .transform(LineSplitter());    // Convert stream to individual lines.
  try {
    await for (var line in lines) {
      print('$line: ${line.length} characters');
    }
    print('File is now closed.');
  } catch (e) {
    print('Error: $e');
  }
}
```

## Write to a file

To write a string to a file, use the [writeAsString] method:

```dart
import 'dart:io';

void main() async {
  final filename = 'file.txt';
  var file = await File(filename).writeAsString('some content');
  // Do something with the file.
}
```

You can also write to a file using a [Stream]. Open the file with [openWrite], which returns an [IOSink] to which you can write data. Be sure to close the sink with the [IOSink.close] method.

```dart
import 'dart:io';

void main() async {
  var file = File('file.txt');
  var sink = file.openWrite();
  sink.write('FILE ACCESSED ${DateTime.now()}\n');
  await sink.flush();

  // Close the IOSink to free system resources.
  await sink.close();
}
```

## The use of asynchronous methods

To avoid unintentional blocking of the program, several methods are asynchronous and return a [Future]. For example, the [length] method, which gets the length of a file, returns a [Future]. Wait for the future to get the result when it's ready.

```dart
import 'dart:io';

void main() async {
  final file = File('file.txt');

  var length = await file.length();
  print(length);
}
```

In addition to length, the [exists], [lastModified], [stat], and other methods, are asynchronous.

## Special 'nul' file

On Linux and Mac '/dev/null' and on Windows '\\?\NUL' refer to a special file, such that all writes to it get consumed and disappear, and all reads produce empty output. Note that on Windows 'nul'(without '\\?\'-prefix) refers to a regular file named 'nul' in current directory.

## Other resources

- The [Files and directories](https://dart.dev/guides/libraries/library-tour#files-and-directories) section of the library tour.

- [Write Command-Line Apps](https://dart.dev/tutorials/server/cmdline), a tutorial about writing command-line apps, includes information about files and directories.

## 构造函数

### new

```dart
File(String path)
```

Creates a [File] object.

If [path] is a relative path, it will be interpreted relative to the current working directory (see [Directory.current]), when used.

If [path] is an absolute path, it will be immune to changes to the current working directory.

### fromRawPath

```dart
File.fromRawPath(Uint8List rawPath)
```

Creates a [File] object from a raw path.

A raw path is a sequence of bytes, as paths are represented by the OS.

### fromUri

```dart
File.fromUri(Uri uri)
```

Create a [File] object from a URI.

If [uri] cannot reference a file this throws [UnsupportedError].

## 实例属性

### absolute

no setter
A [File] with the absolute path of [path].

The absolute path is computed by prefixing a relative path with the current working directory, or returning an absolute path unchanged.

### path

no setter
Get the path of the file.

## 实例方法

### copy

```dart
Future<File> copy(String newPath)
```

Copies this file.

If [newPath] is a relative path, it is resolved against the current working directory ([Directory.current]).

Returns a `Future<File>` that completes with a [File] for the copied file.

If [newPath] identifies an existing file, that file is removed first. If [newPath] identifies an existing directory, the operation fails and the future completes with an exception.

### copySync

```dart
File copySync(String newPath)
```

Synchronously copies this file.

If [newPath] is a relative path, it is resolved against the current working directory ([Directory.current]).

Returns a [File] for the copied file.

If [newPath] identifies an existing file, that file is removed first. If [newPath] identifies an existing directory the operation fails and an exception is thrown.

### create

```dart
Future<File> create({
  bool recursive = false,
  bool exclusive = false,
})
```

Creates the file.

Returns a `Future<File>` that completes with the file when it has been created.

If [recursive] is `false`, the default, the file is created only if all directories in its path already exist. If [recursive] is `true`, any non-existing parent paths are created first.

If [exclusive] is `true` and to-be-created file already exists, this operation completes the future with a [PathExistsException].

If [exclusive] is `false`, existing files are left untouched by [create]. Calling [create] on an existing file still might fail if there are restrictive permissions on the file.

Completes the future with a [FileSystemException] if the operation fails.

### createSync

```dart
void createSync({bool recursive = false, bool exclusive = false})
```

Synchronously creates the file.

If [recursive] is `false`, the default, the file is created only if all directories in its path already exist. If [recursive] is `true`, all non-existing parent paths are created first.

If [exclusive] is `true` and to-be-created file already exists, then a [FileSystemException] is thrown.

If [exclusive] is `false`, existing files are left untouched by [createSync]. Calling [createSync] on an existing file still might fail if there are restrictive permissions on the file.

Throws a [FileSystemException] if the operation fails.

### delete

```dart
Future<FileSystemEntity> delete({bool recursive = false})
```

Deletes this [File].

If [recursive] is `false`:

- If [path] corresponds to a regular file, named pipe or socket, then that path is deleted. If [path] corresponds to a link, and that link resolves to a file, then the link at [path] will be deleted. In all other cases, [delete] completes with a [FileSystemException].

If [recursive] is `true`:

- The [FileSystemEntity] at [path] is deleted regardless of type. If [path] corresponds to a file or link, then that file or link is deleted. If [path] corresponds to a directory, then it and all sub-directories and files in those directories are deleted. Links are not followed when deleting recursively. Only the link is deleted, not its target. This behavior allows [delete] to be used to unconditionally delete any file system object.

If this [File] cannot be deleted, then [delete] completes with a [FileSystemException].

### deleteSync

```dart
void deleteSync({bool recursive = false})
```

Synchronously deletes this [File].

If [recursive] is `false`:

- If [path] corresponds to a regular file, named pipe or socket, then that path is deleted. If [path] corresponds to a link, and that link resolves to a file, then the link at [path] will be deleted. In all other cases, [delete] throws a [FileSystemException].

If [recursive] is `true`:

- The [FileSystemEntity] at [path] is deleted regardless of type. If [path] corresponds to a file or link, then that file or link is deleted. If [path] corresponds to a directory, then it and all sub-directories and files in those directories are deleted. Links are not followed when deleting recursively. Only the link is deleted, not its target. This behavior allows [delete] to be used to unconditionally delete any file system object.

If this [File] cannot be deleted, then [delete] throws a [FileSystemException].

### lastAccessed

```dart
Future<DateTime> lastAccessed()
```

The last-accessed time of the file.

Returns a `Future<DateTime>` that completes with the date and time when the file was last accessed, if the information is available.

Throws a [FileSystemException] if the operation fails.

### lastAccessedSync

```dart
DateTime lastAccessedSync()
```

The last-accessed time of the file.

Returns the date and time when the file was last accessed, if the information is available. Blocks until the information can be returned or it is determined that the information is not available.

Throws a [FileSystemException] if the operation fails.

### lastModified

```dart
Future<DateTime> lastModified()
```

Get the last-modified time of the file.

Returns a `Future<DateTime>` that completes with the date and time when the file was last modified, if the information is available.

Throws a [FileSystemException] if the operation fails.

### lastModifiedSync

```dart
DateTime lastModifiedSync()
```

Get the last-modified time of the file.

Returns the date and time when the file was last modified, if the information is available. Blocks until the information can be returned or it is determined that the information is not available.

Throws a [FileSystemException] if the operation fails.

### length

```dart
Future<int> length()
```

The length of the file.

Returns a `Future<int>` that completes with the length in bytes.

### lengthSync

```dart
int lengthSync()
```

The length of the file provided synchronously.

Throws a [FileSystemException] if the operation fails.

### open

```dart
Future<RandomAccessFile> open({FileMode mode = FileMode.read})
```

Opens the file for random access operations.

Returns a `Future<RandomAccessFile>` that completes with the opened random access file. [RandomAccessFile]s must be closed using the [RandomAccessFile.close] method.

Files can be opened in three modes:

- [FileMode.read]: open the file for reading.

- [FileMode.write]: open the file for both reading and writing and truncate the file to length zero. If the file does not exist the file is created.

- [FileMode.append]: same as [FileMode.write] except that the file is not truncated.

Throws a [FileSystemException] if the operation fails.

### openRead

```dart
Stream<List<int>> openRead([int? start, int? end])
```

Creates a new independent [Stream] for the contents of this file.

If [start] is present, the file will be read from byte-offset [start]. Otherwise from the beginning (index 0).

If [end] is present, only bytes up to byte-index [end] will be read. Otherwise, until end of file.

In order to make sure that system resources are freed, the stream must be read to completion or the subscription on the stream must be cancelled.

If [File] is a [named pipe](https://en.wikipedia.org/wiki/Named_pipe) then the returned [Stream] will wait until the write side of the pipe is closed before signaling "done". If there are no writers attached to the pipe when it is opened, then [Stream.listen] will wait until a writer opens the pipe.

An error opening or reading the file will appear as a [FileSystemException] error event on the returned [Stream], after which the [Stream] is closed. For example:

```dart
// This example will print the "Error reading file" message and the
// `await for` loop will complete normally, without seeing any data
// events.
final stream = File('does-not-exist')
    .openRead()
    .handleError((e) => print('Error reading file: $e'));
await for (final data in stream) {
  print(data);
}
```

### openSync

```dart
RandomAccessFile openSync({FileMode mode = FileMode.read})
```

Synchronously opens the file for random access operations.

The result is a [RandomAccessFile] on which random access operations can be performed. Opened [RandomAccessFile]s must be closed using the [RandomAccessFile.close] method.

See [open] for information on the [mode] argument.

Throws a [FileSystemException] if the operation fails.

### openWrite

```dart
IOSink openWrite({
  FileMode mode = FileMode.write,
  Encoding encoding = utf8,
})
```

Creates a new independent [IOSink] for the file.

The [IOSink] must be closed when no longer used, to free system resources.

An [IOSink] for a file can be opened in two modes:

- [FileMode.write]: truncates the file to length zero.
- [FileMode.append]: sets the initial write position to the end of the file.

When writing strings through the returned [IOSink] the encoding specified using [encoding] will be used. The returned [IOSink] has an `encoding` property which can be changed after the [IOSink] has been created.

The returned [IOSink] does not transform newline characters (`"\n"`) to the platform's conventional line ending (e.g. `"\r\n"` on Windows). Write a [Platform.lineTerminator] if a platform-specific line ending is needed.

If an error occurs while opening or writing to the file, the [IOSink.done] [IOSink.flush], and [IOSink.close] futures will all complete with a [FileSystemException]. You must handle errors from the [IOSink.done] future or the error will be uncaught.

For example, [FutureExtensions.ignore] the [IOSink.done] error and remember to `await` the [IOSink.flush] and [IOSink.close] calls within a `try`/`catch`:

```dart
final sink = File('/tmp').openWrite(); // Can't write to /tmp
sink.done.ignore();
sink.write("This is a test");
try {
  // If one of these isn't awaited, then errors will pass silently!
  await sink.flush();
  await sink.close();
} on FileSystemException catch (e) {
  print('Error writing file: $e');
}
```

To handle errors asynchronously outside of the context of [IOSink.flush] and [IOSink.close], you can [Future.catchError] the [IOSink.done].

```dart
final sink = File('/tmp').openWrite(); // Can't write to /tmp
sink.done.catchError((e) {
 // Handle the error.
});
```

### readAsBytes

```dart
Future<Uint8List> readAsBytes()
```

Reads the entire file contents as a list of bytes.

Returns a `Future<Uint8List>` that completes with the list of bytes that is the contents of the file.

### readAsBytesSync

```dart
Uint8List readAsBytesSync()
```

Synchronously reads the entire file contents as a list of bytes.

Throws a [FileSystemException] if the operation fails.

### readAsLines

```dart
Future<List<String>> readAsLines({Encoding encoding = utf8})
```

Reads the entire file contents as lines of text using the given [Encoding].

Returns a `Future<List<String>>` that completes with the lines once the file contents has been read.

### readAsLinesSync

```dart
List<String> readAsLinesSync({Encoding encoding = utf8})
```

Synchronously reads the entire file contents as lines of text using the given [Encoding].

Throws a [FileSystemException] if the operation fails.

### readAsString

```dart
Future<String> readAsString({Encoding encoding = utf8})
```

Reads the entire file contents as a string using the given [Encoding].

Returns a `Future<String>` that completes with the string once the file contents has been read.

### readAsStringSync

```dart
String readAsStringSync({Encoding encoding = utf8})
```

Synchronously reads the entire file contents as a string using the given [Encoding].

Throws a [FileSystemException] if the operation fails.

### rename

```dart
Future<File> rename(String newPath)
```

Renames this file.

Returns a `Future<File>` that completes with a [File] for the renamed file.

If [newPath] is a relative path, it is resolved against the current working directory ([Directory.current]). This means that simply changing the name of a file, but keeping it the original directory, requires creating a new complete path with the new name at the end. Example:

```dart
Future<File> changeFileNameOnly(File file, String newFileName) {
  var path = file.path;
  var lastSeparator = path.lastIndexOf(Platform.pathSeparator);
  var newPath = path.substring(0, lastSeparator + 1) + newFileName;
  return file.rename(newPath);
}
```

On some platforms, a rename operation cannot move a file between different file systems. If that is the case, instead [copy] the file to the new location and then remove the original.

If [newPath] identifies an existing file or link, that entity is removed first. If [newPath] identifies an existing directory, the operation fails and the future completes with a [FileSystemException].

### renameSync

```dart
File renameSync(String newPath)
```

Synchronously renames this file.

Returns a [File] for the renamed file.

If [newPath] is a relative path, it is resolved against the current working directory ([Directory.current]). This means that simply changing the name of a file, but keeping it the original directory, requires creating a new complete path with the new name at the end. Example:

```dart
File changeFileNameOnlySync(File file, String newFileName) {
  var path = file.path;
  var lastSeparator = path.lastIndexOf(Platform.pathSeparator);
  var newPath = path.substring(0, lastSeparator + 1) + newFileName;
  return file.renameSync(newPath);
}
```

On some platforms, a rename operation cannot move a file between different file systems. If that is the case, instead [copySync] the file to the new location and then [deleteSync] the original.

If [newPath] identifies an existing file or link, that entity is removed first. If [newPath] identifies an existing directory the operation throws a [FileSystemException].

### setLastAccessed

```dart
Future setLastAccessed(DateTime time)
```

Modifies the time the file was last accessed.

Returns a [Future] that completes once the operation has completed.

Throws a [FileSystemException] if the time cannot be set.

### setLastAccessedSync

```dart
void setLastAccessedSync(DateTime time)
```

Synchronously modifies the time the file was last accessed.

Throws a [FileSystemException] if the time cannot be set.

### setLastModified

```dart
Future setLastModified(DateTime time)
```

Modifies the time the file was last modified.

Returns a [Future] that completes once the operation has completed.

Throws a [FileSystemException] if the time cannot be set.

### setLastModifiedSync

```dart
void setLastModifiedSync(DateTime time)
```

Synchronously modifies the time the file was last modified.

If the attributes cannot be set, throws a [FileSystemException].

### writeAsBytes

```dart
Future<File> writeAsBytes(
  List<int> bytes, {
  FileMode mode = FileMode.write,
  bool flush = false,
})
```

Writes a list of bytes to a file.

Opens the file, writes the list of bytes to it, and closes the file. Returns a `Future<File>` that completes with this [File] object once the entire operation has completed.

By default [writeAsBytes] creates the file for writing and truncates the file if it already exists. In order to append the bytes to an existing file, pass [FileMode.append] as the optional mode parameter.

The elements of [bytes] should be integers in the range 0 to 255. Any integer, which is not in that range, is converted to a byte before being written. The conversion is equivalent to doing `value.toUnsigned(8)`.

If the argument [flush] is set to `true`, the data written will be flushed to the file system before the returned future completes.

### writeAsBytesSync

```dart
void writeAsBytesSync(
  List<int> bytes, {
  FileMode mode = FileMode.write,
  bool flush = false,
})
```

Synchronously writes a list of bytes to a file.

Opens the file, writes the list of bytes to it and closes the file.

By default [writeAsBytesSync] creates the file for writing and truncates the file if it already exists. In order to append the bytes to an existing file, pass [FileMode.append] as the optional mode parameter.

The elements of [bytes] should be integers in the range 0 to 255. Any integer, which is not in that range, is converted to a byte before being written. The conversion is equivalent to doing `value.toUnsigned(8)`.

If the [flush] argument is set to `true` data written will be flushed to the file system before returning.

Throws a [FileSystemException] if the operation fails.

### writeAsString

```dart
Future<File> writeAsString(
  String contents, {
  FileMode mode = FileMode.write,
  Encoding encoding = utf8,
  bool flush = false,
})
```

Writes a string to a file.

Opens the file, writes the string in the given encoding, and closes the file. Returns a `Future<File>` that completes with this [File] object once the entire operation has completed.

By default [writeAsString] creates the file for writing and truncates the file if it already exists. In order to append the bytes to an existing file, pass [FileMode.append] as the optional mode parameter.

If the argument [flush] is set to `true`, the data written will be flushed to the file system before the returned future completes.

This method does not transform newline characters (`"\n"`) to the platform conventional line ending (e.g. `"\r\n"` on Windows). Use [Platform.lineTerminator] to separate lines in [contents] if platform conventional line endings are needed.

### writeAsStringSync

```dart
void writeAsStringSync(
  String contents, {
  FileMode mode = FileMode.write,
  Encoding encoding = utf8,
  bool flush = false,
})
```

Synchronously writes a string to a file.

Opens the file, writes the string in the given encoding, and closes the file.

By default [writeAsStringSync] creates the file for writing and truncates the file if it already exists. In order to append the bytes to an existing file, pass [FileMode.append] as the optional mode parameter.

If the [flush] argument is set to `true`, data written will be flushed to the file system before returning.

This method does not transform newline characters (`"\n"`) to the platform conventional line ending (e.g. `"\r\n"` on Windows). Use [Platform.lineTerminator] to separate lines in [contents] if platform conventional line endings are needed.

Throws a [FileSystemException] if the operation fails.
