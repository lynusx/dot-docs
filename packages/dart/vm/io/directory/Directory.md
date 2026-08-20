---
title: Directory
slug: Directory-class
---

对文件系统中一个目录（或称_文件夹_）的引用。

[Directory] 是一个持有 [path] 的对象，可以对该路径执行各种操作。目录的路径可以是[绝对路径](absolute)，也可以是相对路径。由于它是一个 [FileSystemEntity]，因此可以访问其[父目录](parent)。

[Directory] 还提供了对系统临时文件目录 [systemTemp] 的静态访问，以及访问和更改[当前目录](current)的能力。

创建一个新的 [Directory]，以访问具有指定路径的目录：

```dart
var myDir = Directory('myDir');
```

[Directory] 的大多数实例方法都同时提供同步和异步两种版本，例如 [create] 和 [createSync]。除非有特定原因需要使用某个方法的同步版本，否则应优先使用异步版本，以避免阻塞程序。

## 创建目录

以下示例代码使用 [create] 方法创建一个目录。将 `recursive` 参数设为 true 后，即可创建指定名称的目录及其所有必要的父目录（如果它们尚不存在）。

```dart
import 'dart:io';

void main() async {
  // 创建 dir/ 和 dir/subdir/。
  var directory = await Directory('dir/subdir').create(recursive: true);
  print(directory.path);
}
```

## 列出目录中的条目

使用 [list] 或 [listSync] 方法可获取某个目录中包含的文件和子目录。将 `recursive` 设为 true 可递归列出所有子目录。将 `followLinks` 设为 true 可跟随符号链接。list 方法返回一个 [FileSystemEntity] 对象的 [Stream]。监听该流即可在找到每个对象时访问它：

```dart
import 'dart:io';

void main() async {
  // 获取系统临时目录。
  var systemTempDir = Directory.systemTemp;

  // 列出目录内容，递归进入子目录，
  // 但不跟随符号链接。
  await for (var entity in
      systemTempDir.list(recursive: true, followLinks: false)) {
    print(entity.path);
  }
}
```

## 异步方法的使用

I/O 操作在等待完成期间可能会阻塞程序一段时间。为避免这种情况，所有涉及 I/O 的方法都提供了返回 [Future] 的异步版本。该 future 会在 I/O 操作完成时完成。在 I/O 操作进行期间，Dart 程序不会被阻塞，可以继续执行其他操作。

例如，用于判断目录是否存在的 [exists] 方法，会通过 [Future] 异步返回一个布尔值。

```dart
import 'dart:io';

void main() async {
  final myDir = Directory('dir');
  var isThere = await myDir.exists();
  print(isThere ? 'exists' : 'nonexistent');
}
```

除 [exists] 外，[stat]、[rename] 等方法也都是异步的。

## 其他资源

- 库导览中的[文件与目录](https://dart.dev/guides/libraries/library-tour#files-and-directories)一节。

- [编写命令行应用](https://dart.dev/tutorials/server/cmdline)，一篇关于编写命令行应用的教程，其中包含文件和目录相关的内容。

## 构造函数

### new

```dart
Directory(String path)
```

创建一个 [Directory] 对象。

如果 [path] 是相对路径，使用时会将其解释为相对于当前工作目录（参见 [Directory.current]）的路径。

如果 [path] 是绝对路径，则不受当前工作目录变化的影响。

### fromUri

```dart
Directory.fromUri(Uri uri)
```

根据 URI 创建一个 [Directory]。

如果 [uri] 无法引用目录，则会抛出 [UnsupportedError]。

## 静态属性

### current

no setter
创建一个指向当前工作目录的目录对象。

### current

设置 Dart 进程的当前工作目录。

这会影响所有正在运行的 isolate。新设置的值可以是 [Directory] 或 [String]。

新值会原样传递给操作系统的系统调用，因此若以相对路径作为新的工作目录传入，将由操作系统对其进行解析。

请注意，设置当前工作目录是一个同步操作，且会更改_所有_ isolate 的工作目录。

使用此功能时需格外小心——尤其是在涉及异步操作和多个 isolate 的场景下。如果在异步操作尚未完成、或其他 isolate 正在操作文件系统时更改工作目录，可能导致意外结果。

### systemTemp

no setter
系统临时目录。

这是操作系统提供的、用于创建临时文件和目录的目录。系统临时目录的位置因平台而异，在某些平台上可通过环境变量进行控制。

## 实例属性

### absolute

no setter
一个 [Directory]，其路径是此 [Directory] 的绝对路径。

绝对路径的计算方式为：在相对路径前加上当前工作目录；若本身已是绝对路径，则原样返回。

### path

no setter
获取此目录的路径。

### uri

no setter
一个表示该目录位置的 [Uri]。

如果该实体的 [path] 是绝对路径，则该 URI 的 scheme 始终为 “file”；否则 scheme 为空，URI 为相对路径。该 URI 的路径始终以斜杠（'/'）结尾。

## 实例方法

### create

```dart
Future<Directory> create({bool recursive = false})
```

如果该目录不存在，则创建它。

若 [recursive] 为 false，只会创建路径中的最后一级目录。若 [recursive] 为 true，则会创建所有不存在的路径组成部分。如果目录已存在，则不执行任何操作。

返回一个 `Future<Directory>`，在目录创建完成后以此目录完成。如果无法创建该目录，此 future 将以异常完成。

### createSync

```dart
void createSync({bool recursive = false})
```

如果该目录不存在，则同步创建它。

若 [recursive] 为 false，只会创建路径中的最后一级目录。若 [recursive] 为 true，则会创建所有不存在的路径组成部分。如果目录已存在，则不执行任何操作。

如果无法创建该目录，将抛出异常。

### createTemp

```dart
Future<Directory> createTemp([String? prefix])
```

在此目录中创建一个临时目录。

系统会在 [prefix] 后追加额外的随机字符，以生成唯一的目录名。如果 [prefix] 缺省或为 null，则使用空字符串作为 [prefix]。

返回一个 `Future<Directory>`，以新创建的临时目录完成。

### createTempSync

```dart
Directory createTempSync([String? prefix])
```

在此目录中同步创建一个临时目录。

系统会在 [prefix] 后追加额外的随机字符，以生成唯一的目录名。如果 [prefix] 缺省或为 null，则使用空字符串作为 [prefix]。

返回新创建的临时目录。

### delete

```dart
Future<FileSystemEntity> delete({bool recursive = false})
```

删除此 [Directory]。

若 [recursive] 为 `false`：

- 如果 [path] 对应一个空目录，则删除该目录。如果 [path] 对应一个链接，且该链接解析后指向一个目录，则会删除 [path] 处的该链接。在所有其他情况下，[delete] 都将以 [FileSystemException] 完成。

若 [recursive] 为 `true`：

- 无论类型如何，都会删除 [path] 处的 [FileSystemEntity]。如果 [path] 对应一个文件或链接，则删除该文件或链接。如果 [path] 对应一个目录，则该目录及其所有子目录和文件都会被删除。递归删除时不会跟随链接，只会删除链接本身，而不会删除其目标。这一行为使得 [delete] 可用于无条件删除任意文件系统对象。

如果此 [Directory] 无法被删除，[delete] 将以 [FileSystemException] 完成。

### deleteSync

```dart
void deleteSync({bool recursive = false})
```

同步删除此 [Directory]。

若 [recursive] 为 `false`：

- 如果 [path] 对应一个空目录，则删除该目录。如果 [path] 对应一个链接，且该链接解析后指向一个目录，则会删除 [path] 处的该链接。在所有其他情况下，[delete] 都将抛出 [FileSystemException]。

若 [recursive] 为 `true`：

- 无论类型如何，都会删除 [path] 处的 [FileSystemEntity]。如果 [path] 对应一个文件或链接，则删除该文件或链接。如果 [path] 对应一个目录，则该目录及其所有子目录和文件都会被删除。递归删除时不会跟随链接，只会删除链接本身，而不会删除其目标。这一行为使得 [delete] 可用于无条件删除任意文件系统对象。

如果此 [Directory] 无法被删除，[delete] 将抛出 [FileSystemException]。

### list

```dart
Stream<FileSystemEntity> list({
  bool recursive = false,
  bool followLinks = true,
})
```

列出此 [Directory] 的子目录和文件。

可选择递归进入子目录。

如果 [followLinks] 为 `false`，则发现的任何符号链接都会以 [Link] 对象的形式报告，而不是作为目录或文件报告，且不会递归进入。

如果 [followLinks] 为 `true`，则有效链接会根据其指向的对象被报告为目录或文件；若 [recursive] 为 `true`，还会递归进入指向目录的链接。

失效链接会以 [Link] 对象的形式报告。

如果符号链接在文件系统中形成了循环，递归列出时不会在同一次递归下降过程中对同一链接跟随两次，而是在第二次遇到该链接时将其报告为 [Link]。

返回结果是一个 [Stream]，其中包含目录、文件和链接对应的 [FileSystemEntity] 对象。该 [Stream] 中条目的顺序是任意的，且不包含特殊条目 `'.'` 和 `'..'`。

### listSync

```dart
List<FileSystemEntity> listSync({
  bool recursive = false,
  bool followLinks = true,
})
```

列出此 [Directory] 的子目录和文件，可选择递归进入子目录。

如果 [followLinks] 为 `false`，则发现的任何符号链接都会以 [Link] 对象的形式报告，而不是作为目录或文件报告，且不会递归进入。

如果 [followLinks] 为 `true`，则有效链接会根据其指向的对象被报告为目录或文件；若 [recursive] 为 `true`，还会递归进入指向目录的链接。

失效链接会以 [Link] 对象的形式报告。

如果链接在文件系统中形成了循环，递归列出时不会在同一次递归下降过程中对同一链接跟随两次，而是在第二次遇到该链接时将其报告为 [Link]。

返回一个 [List]，其中包含目录、文件和链接对应的 [FileSystemEntity] 对象。该 [List] 中条目的顺序是任意的，且不包含特殊条目 `'.'` 和 `'..'`。

### rename

```dart
Future<Directory> rename(String newPath)
```

重命名此目录。

返回一个 `Future<Directory>`，以重命名后目录对应的 [Directory] 完成。

如果 [newPath] 指向一个已存在的目录，其行为因平台而异。在所有平台上，如果该已存在的目录非空，此 future 都会以 [FileSystemException] 完成。在 POSIX 系统上，如果 [newPath] 指向一个已存在的空目录，则会先删除该目录，再重命名此目录。

如果 [newPath] 指向一个已存在的文件或链接，此操作将失败，此 future 将以 [FileSystemException] 完成。

### renameSync

```dart
Directory renameSync(String newPath)
```

同步重命名此目录。

返回重命名后目录对应的 [Directory]。

如果 [newPath] 指向一个已存在的目录，其行为因平台而异。在所有平台上，如果该已存在的目录非空，都会抛出 [FileSystemException]。在 POSIX 系统上，如果 [newPath] 指向一个已存在的空目录，则会先删除该目录，再重命名此目录。

如果 [newPath] 指向一个已存在的文件或链接，此操作将失败，并抛出 [FileSystemException]。

### toString

```dart
String toString()
```

返回此 [Directory] 的一个人类可读的表示形式。
