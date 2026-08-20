---
title: File
slug: File-class
---

对文件系统中一个文件的引用。

`File` 持有一个 [path]，可以对该路径执行各种操作。你可以使用继承自 [FileSystemEntity] 的属性 [parent] 获取该文件的父目录。

创建一个带有路径名的新 `File` 对象，即可从程序中访问文件系统上指定的文件。

```dart
var myFile = File('file.txt');
```

`File` 类包含用于操作文件及其内容的方法。使用此类中的方法，你可以打开和关闭文件、对文件进行读写、创建和删除文件，以及检查文件是否存在。

在读写文件时，你可以使用流（通过 [openRead]）、随机访问操作（通过 [open]），或诸如 [readAsString] 之类的便捷方法。

此类中的大多数方法都以同步和异步成对出现，例如 [readAsString] 和 [readAsStringSync]。除非有特定原因需要使用某个方法的同步版本，否则应优先使用异步版本，以避免阻塞程序。

## 若 path 是一个链接

如果 [path] 是一个符号链接而非文件，则 `File` 的各方法会作用于该链接最终指向的目标，但 [delete] 和 [deleteSync] 除外——它们作用于链接本身。

## 从文件中读取

以下示例代码使用异步方法 [readAsString]，将文件的全部内容以字符串形式读取出来：

```dart
import 'dart:async';
import 'dart:io';

void main() {
  File('file.txt').readAsString().then((String contents) {
    print(contents);
  });
}
```

一种更灵活、更实用的读取文件的方式是使用 [Stream]。使用 [openRead] 打开文件，它会返回一个流，以字节块的形式提供文件中的数据。读取该流即可在数据可用时处理文件内容。你可以依次使用多个转换器，将文件内容转换为所需格式，或将其准备好用于输出。

在读取大文件、需要用转换器处理数据，或需要与其他 API（例如 [WebSocket]）兼容时，可能会用到流。

```dart
import 'dart:io';
import 'dart:convert';
import 'dart:async';

void main() async {
  final file = File('file.txt');
  Stream<String> lines = file.openRead()
    .transform(utf8.decoder)       // 将字节解码为 UTF-8。
    .transform(LineSplitter());    // 将流转换为一行行文本。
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

## 写入文件

要将字符串写入文件，使用 [writeAsString] 方法：

```dart
import 'dart:io';

void main() async {
  final filename = 'file.txt';
  var file = await File(filename).writeAsString('some content');
  // 对该文件做进一步处理。
}
```

你也可以使用 [Stream] 写入文件。使用 [openWrite] 打开文件，它会返回一个可用于写入数据的 [IOSink]。写入完成后务必使用 [IOSink.close] 方法关闭该 sink。

```dart
import 'dart:io';

void main() async {
  var file = File('file.txt');
  var sink = file.openWrite();
  sink.write('FILE ACCESSED ${DateTime.now()}\n');
  await sink.flush();

  // 关闭 IOSink 以释放系统资源。
  await sink.close();
}
```

## 异步方法的使用

为避免无意间阻塞程序，多个方法都是异步的，返回一个 [Future]。例如，用于获取文件长度的 [length] 方法就返回一个 [Future]。等待该 future 完成，即可在结果就绪时获取它。

```dart
import 'dart:io';

void main() async {
  final file = File('file.txt');

  var length = await file.length();
  print(length);
}
```

除 length 外，[exists]、[lastModified]、[stat] 等方法也都是异步的。

## 特殊的 “nul” 文件

在 Linux 和 Mac 上，'/dev/null' 指向一个特殊文件；在 Windows 上，'\\?\NUL' 指向该特殊文件——对它的所有写入都会被消耗并消失，对它的所有读取都会产生空输出。请注意，在 Windows 上，'nul'（不带 '\\?\' 前缀）指的是当前目录下一个名为 'nul' 的普通文件。

## 其他资源

- 库导览中的[文件与目录](https://dart.dev/guides/libraries/library-tour#files-and-directories)一节。

- [编写命令行应用](https://dart.dev/tutorials/server/cmdline)，一篇关于编写命令行应用的教程，其中包含文件和目录相关的内容。

## 构造函数

### new

```dart
File(String path)
```

创建一个 [File] 对象。

如果 [path] 是相对路径，使用时会将其解释为相对于当前工作目录（参见 [Directory.current]）的路径。

如果 [path] 是绝对路径，则不受当前工作目录变化的影响。

### fromRawPath

```dart
File.fromRawPath(Uint8List rawPath)
```

根据原始路径创建一个 [File] 对象。

原始路径是一个字节序列，即操作系统表示路径所用的形式。

### fromUri

```dart
File.fromUri(Uri uri)
```

根据 URI 创建一个 [File] 对象。

如果 [uri] 无法引用文件，则会抛出 [UnsupportedError]。

## 实例属性

### absolute

no setter
一个 [File]，其路径为 [path] 的绝对路径。

绝对路径的计算方式为：在相对路径前加上当前工作目录；若本身已是绝对路径，则原样返回。

### path

no setter
获取该文件的路径。

## 实例方法

### copy

```dart
Future<File> copy(String newPath)
```

复制此文件。

如果 [newPath] 是相对路径，会相对于当前工作目录（[Directory.current]）进行解析。

返回一个 `Future<File>`，以复制得到的文件对应的 [File] 完成。

如果 [newPath] 指向一个已存在的文件，会先移除该文件。如果 [newPath] 指向一个已存在的目录，此操作将失败，此 future 将以异常完成。

### copySync

```dart
File copySync(String newPath)
```

同步复制此文件。

如果 [newPath] 是相对路径，会相对于当前工作目录（[Directory.current]）进行解析。

返回复制得到的文件对应的 [File]。

如果 [newPath] 指向一个已存在的文件，会先移除该文件。如果 [newPath] 指向一个已存在的目录，此操作将失败，并抛出异常。

### create

```dart
Future<File> create({
  bool recursive = false,
  bool exclusive = false,
})
```

创建该文件。

返回一个 `Future<File>`，在文件创建完成后以此文件完成。

若 [recursive] 为 `false`（默认值），只有当其路径中的所有目录都已存在时才会创建该文件。若 [recursive] 为 `true`，则会先创建所有不存在的父路径。

若 [exclusive] 为 `true`，且待创建的文件已经存在，此操作会以 [PathExistsException] 完成该 future。

若 [exclusive] 为 `false`，[create] 不会改动已存在的文件。即便如此，如果文件上设置了限制性权限，对已存在文件调用 [create] 仍可能失败。

如果操作失败，将以 [FileSystemException] 完成该 future。

### createSync

```dart
void createSync({bool recursive = false, bool exclusive = false})
```

同步创建该文件。

若 [recursive] 为 `false`（默认值），只有当其路径中的所有目录都已存在时才会创建该文件。若 [recursive] 为 `true`，则会先创建所有不存在的父路径。

若 [exclusive] 为 `true`，且待创建的文件已经存在，则会抛出 [FileSystemException]。

若 [exclusive] 为 `false`，[createSync] 不会改动已存在的文件。即便如此，如果文件上设置了限制性权限，对已存在文件调用 [createSync] 仍可能失败。

如果操作失败，将抛出 [FileSystemException]。

### delete

```dart
Future<FileSystemEntity> delete({bool recursive = false})
```

删除此 [File]。

若 [recursive] 为 `false`：

- 如果 [path] 对应一个普通文件、命名管道或套接字，则删除该路径。如果 [path] 对应一个链接，且该链接解析后指向一个文件，则会删除 [path] 处的该链接。在所有其他情况下，[delete] 都将以 [FileSystemException] 完成。

若 [recursive] 为 `true`：

- 无论类型如何，都会删除 [path] 处的 [FileSystemEntity]。如果 [path] 对应一个文件或链接，则删除该文件或链接。如果 [path] 对应一个目录，则该目录及其所有子目录和文件都会被删除。递归删除时不会跟随链接，只会删除链接本身，而不会删除其目标。这一行为使得 [delete] 可用于无条件删除任意文件系统对象。

如果此 [File] 无法被删除，[delete] 将以 [FileSystemException] 完成。

### deleteSync

```dart
void deleteSync({bool recursive = false})
```

同步删除此 [File]。

若 [recursive] 为 `false`：

- 如果 [path] 对应一个普通文件、命名管道或套接字，则删除该路径。如果 [path] 对应一个链接，且该链接解析后指向一个文件，则会删除 [path] 处的该链接。在所有其他情况下，[delete] 都将抛出 [FileSystemException]。

若 [recursive] 为 `true`：

- 无论类型如何，都会删除 [path] 处的 [FileSystemEntity]。如果 [path] 对应一个文件或链接，则删除该文件或链接。如果 [path] 对应一个目录，则该目录及其所有子目录和文件都会被删除。递归删除时不会跟随链接，只会删除链接本身，而不会删除其目标。这一行为使得 [delete] 可用于无条件删除任意文件系统对象。

如果此 [File] 无法被删除，[delete] 将抛出 [FileSystemException]。

### lastAccessed

```dart
Future<DateTime> lastAccessed()
```

该文件的最后访问时间。

返回一个 `Future<DateTime>`；如果该信息可用，将以文件最后一次被访问的日期和时间完成。

如果操作失败，将抛出 [FileSystemException]。

### lastAccessedSync

```dart
DateTime lastAccessedSync()
```

该文件的最后访问时间。

如果该信息可用，返回文件最后一次被访问的日期和时间。此调用会阻塞，直至该信息可以返回，或确定该信息不可用为止。

如果操作失败，将抛出 [FileSystemException]。

### lastModified

```dart
Future<DateTime> lastModified()
```

获取该文件的最后修改时间。

返回一个 `Future<DateTime>`；如果该信息可用，将以文件最后一次被修改的日期和时间完成。

如果操作失败，将抛出 [FileSystemException]。

### lastModifiedSync

```dart
DateTime lastModifiedSync()
```

获取该文件的最后修改时间。

如果该信息可用，返回文件最后一次被修改的日期和时间。此调用会阻塞，直至该信息可以返回，或确定该信息不可用为止。

如果操作失败，将抛出 [FileSystemException]。

### length

```dart
Future<int> length()
```

该文件的长度。

返回一个 `Future<int>`，以文件的字节长度完成。

### lengthSync

```dart
int lengthSync()
```

以同步方式提供该文件的长度。

如果操作失败，将抛出 [FileSystemException]。

### open

```dart
Future<RandomAccessFile> open({FileMode mode = FileMode.read})
```

打开该文件以进行随机访问操作。

返回一个 `Future<RandomAccessFile>`，以打开后的随机访问文件完成。[RandomAccessFile] 必须使用 [RandomAccessFile.close] 方法关闭。

文件可以以三种模式打开：

- [FileMode.read]：以只读方式打开文件。

- [FileMode.write]：以可读写方式打开文件，并将文件长度截断为零。如果文件不存在，则会创建该文件。

- [FileMode.append]：与 [FileMode.write] 相同，但不截断文件。

如果操作失败，将抛出 [FileSystemException]。

### openRead

```dart
Stream<List<int>> openRead([int? start, int? end])
```

为此文件的内容创建一个新的独立 [Stream]。

如果指定了 [start]，将从字节偏移量 [start] 处开始读取文件；否则从起始位置（索引 0）开始读取。

如果指定了 [end]，则只读取到字节索引 [end] 为止；否则读取到文件末尾。

为确保系统资源得到释放，必须将该流读取至完成，或取消该流上的订阅。

如果 [File] 是一个[命名管道](https://en.wikipedia.org/wiki/Named_pipe)，则返回的 [Stream] 会等待该管道的写入端关闭后才发出“完成”信号。如果打开该管道时没有任何写入方接入，[Stream.listen] 将等待直到有写入方打开该管道。

打开或读取文件时发生的错误，会在返回的 [Stream] 上以 [FileSystemException] 错误事件的形式出现，之后该 [Stream] 会被关闭。例如：

```dart
// 此示例将打印 "Error reading file" 消息，
// `await for` 循环会正常结束，且不会看到任何数据事件。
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

同步打开该文件以进行随机访问操作。

结果是一个 [RandomAccessFile]，可以在其上执行随机访问操作。打开后的 [RandomAccessFile] 必须使用 [RandomAccessFile.close] 方法关闭。

有关 [mode] 参数的说明，请参阅 [open]。

如果操作失败，将抛出 [FileSystemException]。

### openWrite

```dart
IOSink openWrite({
  FileMode mode = FileMode.write,
  Encoding encoding = utf8,
})
```

为该文件创建一个新的独立 [IOSink]。

不再使用该 [IOSink] 时必须将其关闭，以释放系统资源。

文件对应的 [IOSink] 可以以两种模式打开：

- [FileMode.write]：将文件长度截断为零。
- [FileMode.append]：将初始写入位置设置为文件末尾。

通过返回的 [IOSink] 写入字符串时，会使用 [encoding] 指定的编码。返回的 [IOSink] 有一个 `encoding` 属性，可在 [IOSink] 创建后修改。

返回的 [IOSink] 不会将换行符（`"\n"`）转换为平台惯用的行结束符（例如 Windows 上的 `"\r\n"`）。如需使用平台特定的行结束符，请写入 [Platform.lineTerminator]。

如果在打开或写入文件时发生错误，[IOSink.done]、[IOSink.flush] 和 [IOSink.close] 对应的 future 都会以 [FileSystemException] 完成。你必须处理来自 [IOSink.done] future 的错误，否则该错误将不会被捕获。

例如，可以 [FutureExtensions.ignore] 掉 [IOSink.done] 的错误，并记得在 `try`/`catch` 中 `await` [IOSink.flush] 和 [IOSink.close] 调用：

```dart
final sink = File('/tmp').openWrite(); // 无法写入 /tmp
sink.done.ignore();
sink.write("This is a test");
try {
  // 如果其中一个调用没有被 await，相应的错误就会被静默忽略！
  await sink.flush();
  await sink.close();
} on FileSystemException catch (e) {
  print('Error writing file: $e');
}
```

要在 [IOSink.flush] 和 [IOSink.close] 的上下文之外异步处理错误，可以对 [IOSink.done] 使用 [Future.catchError]。

```dart
final sink = File('/tmp').openWrite(); // 无法写入 /tmp
sink.done.catchError((e) {
 // 处理该错误。
});
```

### readAsBytes

```dart
Future<Uint8List> readAsBytes()
```

将文件的全部内容读取为一组字节。

返回一个 `Future<Uint8List>`，以构成文件内容的字节列表完成。

### readAsBytesSync

```dart
Uint8List readAsBytesSync()
```

同步将文件的全部内容读取为一组字节。

如果操作失败，将抛出 [FileSystemException]。

### readAsLines

```dart
Future<List<String>> readAsLines({Encoding encoding = utf8})
```

使用给定的 [Encoding]，将文件的全部内容按行读取为文本。

返回一个 `Future<List<String>>`，在文件内容读取完成后以各行文本完成。

### readAsLinesSync

```dart
List<String> readAsLinesSync({Encoding encoding = utf8})
```

使用给定的 [Encoding]，同步将文件的全部内容按行读取为文本。

如果操作失败，将抛出 [FileSystemException]。

### readAsString

```dart
Future<String> readAsString({Encoding encoding = utf8})
```

使用给定的 [Encoding]，将文件的全部内容读取为字符串。

返回一个 `Future<String>`，在文件内容读取完成后以该字符串完成。

### readAsStringSync

```dart
String readAsStringSync({Encoding encoding = utf8})
```

使用给定的 [Encoding]，同步将文件的全部内容读取为字符串。

如果操作失败，将抛出 [FileSystemException]。

### rename

```dart
Future<File> rename(String newPath)
```

重命名此文件。

返回一个 `Future<File>`，以重命名后文件对应的 [File] 完成。

如果 [newPath] 是相对路径，会相对于当前工作目录（[Directory.current]）进行解析。这意味着，若只想修改文件名而将其保留在原目录中，需要构造一个以新文件名结尾的完整新路径。示例：

```dart
Future<File> changeFileNameOnly(File file, String newFileName) {
  var path = file.path;
  var lastSeparator = path.lastIndexOf(Platform.pathSeparator);
  var newPath = path.substring(0, lastSeparator + 1) + newFileName;
  return file.rename(newPath);
}
```

在某些平台上，重命名操作无法在不同文件系统之间移动文件。若是这种情况，请改为使用 [copy] 将文件复制到新位置，再删除原文件。

如果 [newPath] 指向一个已存在的文件或链接，会先移除该对象。如果 [newPath] 指向一个已存在的目录，此操作将失败，此 future 将以 [FileSystemException] 完成。

### renameSync

```dart
File renameSync(String newPath)
```

同步重命名此文件。

返回重命名后文件对应的 [File]。

如果 [newPath] 是相对路径，会相对于当前工作目录（[Directory.current]）进行解析。这意味着，若只想修改文件名而将其保留在原目录中，需要构造一个以新文件名结尾的完整新路径。示例：

```dart
File changeFileNameOnlySync(File file, String newFileName) {
  var path = file.path;
  var lastSeparator = path.lastIndexOf(Platform.pathSeparator);
  var newPath = path.substring(0, lastSeparator + 1) + newFileName;
  return file.renameSync(newPath);
}
```

在某些平台上，重命名操作无法在不同文件系统之间移动文件。若是这种情况，请改为使用 [copySync] 将文件复制到新位置，再用 [deleteSync] 删除原文件。

如果 [newPath] 指向一个已存在的文件或链接，会先移除该对象。如果 [newPath] 指向一个已存在的目录，此操作将抛出 [FileSystemException]。

### setLastAccessed

```dart
Future setLastAccessed(DateTime time)
```

修改该文件的最后访问时间。

返回一个 [Future]，在操作完成后完成。

如果无法设置该时间，将抛出 [FileSystemException]。

### setLastAccessedSync

```dart
void setLastAccessedSync(DateTime time)
```

同步修改该文件的最后访问时间。

如果无法设置该时间，将抛出 [FileSystemException]。

### setLastModified

```dart
Future setLastModified(DateTime time)
```

修改该文件的最后修改时间。

返回一个 [Future]，在操作完成后完成。

如果无法设置该时间，将抛出 [FileSystemException]。

### setLastModifiedSync

```dart
void setLastModifiedSync(DateTime time)
```

同步修改该文件的最后修改时间。

如果无法设置这些属性，将抛出 [FileSystemException]。

### writeAsBytes

```dart
Future<File> writeAsBytes(
  List<int> bytes, {
  FileMode mode = FileMode.write,
  bool flush = false,
})
```

将一组字节写入文件。

打开文件，将这组字节写入其中，然后关闭文件。返回一个 `Future<File>`，在整个操作完成后以此 [File] 对象完成。

默认情况下，[writeAsBytes] 会以写入方式创建文件，如果文件已存在则将其截断。若要将字节追加到已有文件末尾，请传入可选参数 [FileMode.append] 作为 mode。

[bytes] 中的元素应为 0 到 255 范围内的整数。不在该范围内的整数在写入前会被转换为字节，转换方式等同于执行 `value.toUnsigned(8)`。

如果参数 [flush] 设为 `true`，写入的数据会在返回的 future 完成之前刷新到文件系统。

### writeAsBytesSync

```dart
void writeAsBytesSync(
  List<int> bytes, {
  FileMode mode = FileMode.write,
  bool flush = false,
})
```

同步将一组字节写入文件。

打开文件，将这组字节写入其中，然后关闭文件。

默认情况下，[writeAsBytesSync] 会以写入方式创建文件，如果文件已存在则将其截断。若要将字节追加到已有文件末尾，请传入可选参数 [FileMode.append] 作为 mode。

[bytes] 中的元素应为 0 到 255 范围内的整数。不在该范围内的整数在写入前会被转换为字节，转换方式等同于执行 `value.toUnsigned(8)`。

如果参数 [flush] 设为 `true`，写入的数据会在此方法返回之前刷新到文件系统。

如果操作失败，将抛出 [FileSystemException]。

### writeAsString

```dart
Future<File> writeAsString(
  String contents, {
  FileMode mode = FileMode.write,
  Encoding encoding = utf8,
  bool flush = false,
})
```

将字符串写入文件。

打开文件，以给定编码写入该字符串，然后关闭文件。返回一个 `Future<File>`，在整个操作完成后以此 [File] 对象完成。

默认情况下，[writeAsString] 会以写入方式创建文件，如果文件已存在则将其截断。若要将字节追加到已有文件末尾，请传入可选参数 [FileMode.append] 作为 mode。

如果参数 [flush] 设为 `true`，写入的数据会在返回的 future 完成之前刷新到文件系统。

此方法不会将换行符（`"\n"`）转换为平台惯用的行结束符（例如 Windows 上的 `"\r\n"`）。如果需要使用平台惯用的行结束符来分隔 [contents] 中的各行，请使用 [Platform.lineTerminator]。

### writeAsStringSync

```dart
void writeAsStringSync(
  String contents, {
  FileMode mode = FileMode.write,
  Encoding encoding = utf8,
  bool flush = false,
})
```

同步将字符串写入文件。

打开文件，以给定编码写入该字符串，然后关闭文件。

默认情况下，[writeAsStringSync] 会以写入方式创建文件，如果文件已存在则将其截断。若要将字节追加到已有文件末尾，请传入可选参数 [FileMode.append] 作为 mode。

如果参数 [flush] 设为 `true`，写入的数据会在此方法返回之前刷新到文件系统。

此方法不会将换行符（`"\n"`）转换为平台惯用的行结束符（例如 Windows 上的 `"\r\n"`）。如果需要使用平台惯用的行结束符来分隔 [contents] 中的各行，请使用 [Platform.lineTerminator]。

如果操作失败，将抛出 [FileSystemException]。
