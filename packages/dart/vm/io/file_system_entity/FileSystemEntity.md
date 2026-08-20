---
title: FileSystemEntity
slug: FileSystemEntity-class
---

[File]、[Directory] 和 [Link] 的公共父类。

[FileSystemEntity] 对象由目录列表操作返回。要判断某个 [FileSystemEntity] 是 [File]、[Directory] 还是 [Link]，可执行类型检查：

```dart
if (entity is File) (entity as File).readAsStringSync();
```

也可以使用 [type] 或 [typeSync] 方法来判断文件系统对象的类型。

此类中的大多数方法都同时提供同步和异步两种版本，例如 [exists] 和 [existsSync]。除非有特定原因需要使用某个方法的同步版本，否则应优先使用异步版本，以避免阻塞程序。

下面演示了 exists 方法的用法：

```dart
var isThere = await entity.exists();
print(isThere ? 'exists' : 'nonexistent');
```

## 其他资源

- 库导览中的[文件与目录](https://dart.dev/guides/libraries/library-tour#files-and-directories)一节。

- [编写命令行应用](https://dart.dev/tutorials/server/cmdline)，一篇关于编写命令行应用的教程，其中包含文件和目录相关的内容。

## 静态属性

### isWatchSupported

no setter
测试当前系统是否支持 [watch]。

OS X 10.6 及以下版本不受支持。

## 静态方法

### identical

```dart
Future<bool> identical(String path1, String path2)
```

检查两个路径是否指向文件系统中的同一个对象。

返回一个 `Future<bool>`，以检查结果完成。

将链接与其目标进行比较会返回 `false`，比较两个指向同一目标的链接同样返回 `false`。要检查链接的目标，请显式使用 Link.target 来获取。不过，路径中出现的目录链接在查找文件系统对象时会被跟随解析。

如果其中一个路径指向的对象不存在，返回的 Future 将以错误完成。

### identicalSync

```dart
bool identicalSync(String path1, String path2)
```

同步检查两个路径是否指向文件系统中的同一个对象。

将链接与其目标进行比较会返回 `false`，比较两个指向同一目标的链接同样返回 `false`。要检查链接的目标，请显式使用 Link.target 来获取。不过，路径中出现的目录链接在查找文件系统对象时会被跟随解析。

如果其中一个路径指向的对象不存在，将抛出错误。

### isDirectory

```dart
Future<bool> isDirectory(String path)
```

[path] 是否指向一个目录。

检查 `type(path)` 是否返回 [FileSystemEntityType.directory]。

### isDirectorySync

```dart
bool isDirectorySync(String path)
```

同步检查 [path] 是否指向一个目录。

检查 `typeSync(path)` 是否返回 [FileSystemEntityType.directory]。

### isFile

```dart
Future<bool> isFile(String path)
```

[path] 是否指向一个文件。

检查 `type(path)` 是否返回 [FileSystemEntityType.file]。

### isFileSync

```dart
bool isFileSync(String path)
```

同步检查 [path] 是否指向一个文件。

检查 `typeSync(path)` 是否返回 [FileSystemEntityType.file]。

### isLink

```dart
Future<bool> isLink(String path)
```

[path] 是否指向一个链接。

检查 `type(path, followLinks: false)` 是否返回 [FileSystemEntityType.link]。

### isLinkSync

```dart
bool isLinkSync(String path)
```

同步检查 [path] 是否指向一个链接。

检查 `typeSync(path, followLinks: false)` 是否返回 [FileSystemEntityType.link]。

### parentOf

```dart
String parentOf(String path)
```

某个路径的父路径。

使用平台的路径分隔符拆分路径，找到路径的最后一个组成部分，并返回该部分之前的前缀。

不会移除 Windows 路径的根组成部分，例如 “C:\\” 或 “\\\\server_name\\”。返回结果中 [path] 的最后一部分会包含一个尾部路径分隔符，但整体不会带有尾部路径分隔符。

### type

```dart
Future<FileSystemEntityType> type(
  String path, {
  bool followLinks = true,
})
```

查找路径所指向的文件系统对象的类型。

返回一个 `Future<FileSystemEntityType>`，其完成结果与 [typeSync] 相同。

### typeSync

```dart
FileSystemEntityType typeSync(
  String path, {
  bool followLinks = true,
})
```

同步查找路径所指向的文件系统对象的类型。

如果 [path] 未指向任何文件系统对象，或在查找该路径过程中发生了其他错误，则返回 [FileSystemEntityType.notFound]。

如果 [path] 指向一个链接且 [followLinks] 为 `true`，则结果会针对该链接所指向的文件系统对象；若该对象不存在，则结果为 [FileSystemEntityType.notFound]。如果 [path] 指向一个链接且 [followLinks] 为 `false`，则结果为 [FileSystemEntityType.link]。

## 实例属性

### absolute

no setter
一个 [FileSystemEntity]，其路径为 [path] 的绝对路径。

返回实例的类型与此实体的类型相同。

如果某文件系统实体的路径本身已是绝对路径（由 [isAbsolute] 判定），则直接返回该实体。对于非绝对路径，_在可能的情况下_，返回的实体会是绝对路径（[isAbsolute]），但仍指向同一个文件系统对象。

### isAbsolute

no setter
此对象的路径是否为绝对路径。

绝对路径不依赖于当前工作目录（[Directory.current]）。非绝对路径必须相对于当前工作目录进行解释。

在 Windows 上，如果路径以 `\\`（两个反斜杠，表示 UNC 路径）开头，或以 `a` 到 `z` 之间的驱动器字母（大写或小写均可）后跟 `:\` 或 `:/` 开头，则该路径为绝对路径。因此，例如 `\file.ext` 就不是绝对路径，因为它依赖于当前驱动器字母。

在非 Windows 平台上，以 `/` 开头的路径为绝对路径。

如果路径不是绝对路径，可使用 [absolute] 获取一个绝对路径的实体，该实体在可能的情况下引用文件系统中的同一个对象。

### parent

no setter
此实体的父目录。

### uri

no setter
一个表示该文件系统实体位置的 [Uri]。

如果该实体的 [path] 是绝对路径，返回的 URI 的 scheme 始终为 “file”；否则 scheme 为空，URI 为相对路径。

## 实例方法

### delete

```dart
Future<FileSystemEntity> delete({bool recursive = false})
```

删除此 [FileSystemEntity]。

具体细节因 [FileSystemEntity] 的类型而异：

- [Directory.delete]
- [File.delete]
- [Link.delete]

### deleteSync

```dart
void deleteSync({bool recursive = false})
```

同步删除此 [FileSystemEntity]。

具体细节因 [FileSystemEntity] 的类型而异：

- [Directory.deleteSync]
- [File.deleteSync]
- [Link.deleteSync]

### exists

```dart
Future<bool> exists()
```

检查此路径对应的文件系统实体是否存在。

返回一个 `Future<bool>`，以检查结果完成。

由于 [FileSystemEntity] 是抽象类，每个 [FileSystemEntity] 对象实际上都是其子类 [File]、[Directory] 或 [Link] 之一的实例。在这些子类的实例上调用 [exists]，会检查该对象在文件系统中是否存在_并且_类型是否正确（文件、目录或链接）。若要检查某路径是否指向文件系统中的某个对象、而不关心其具体类型，请使用静态方法 [type]。

### existsSync

```dart
bool existsSync()
```

同步检查此路径对应的文件系统实体是否存在。

由于 [FileSystemEntity] 是抽象类，每个 [FileSystemEntity] 对象实际上都是其子类 [File]、[Directory] 或 [Link] 之一的实例。在这些子类的实例上调用 [existsSync]，会检查该对象在文件系统中是否存在并且类型是否正确（文件、目录或链接）。若要检查某路径是否指向文件系统中的某个对象、而不关心其具体类型，请使用静态方法 [typeSync]。

### rename

```dart
Future<FileSystemEntity> rename(String newPath)
```

重命名此文件系统实体。

返回一个 `Future<FileSystemEntity>`，以重命名后实体对应的 [FileSystemEntity] 实例完成。

### renameSync

```dart
FileSystemEntity renameSync(String newPath)
```

同步重命名此文件系统实体。

返回重命名后实体对应的 [FileSystemEntity] 实例。

### resolveSymbolicLinks

```dart
Future<String> resolveSymbolicLinks()
```

解析某个文件系统对象相对于当前工作目录的路径。

解析路径上的所有符号链接，并解析所有 `..` 和 `.` 路径段。

[resolveSymbolicLinks] 使用操作系统原生的文件系统 API 来解析路径：在 Linux 和 OS X 上使用 `realpath` 函数，在 Windows 上使用 `GetFinalPathNameByHandle` 函数。如果该路径未指向任何已存在的文件系统对象，`resolveSymbolicLinks` 将抛出 `FileSystemException`。

在 Windows 上，`..` 路径段会在解析符号链接_之前_被解析；而在其他平台上，符号链接会先_解析为其目标_，之后再处理后面的 `..`。

为确保在所有平台上行为一致，应在调用 `resolveSymbolicLinks` 之前先解析 `..` 路径段。一种实现方式是使用 [Uri] 类：

```dart
var path = Uri.parse('.').resolveUri(Uri.file(input)).toFilePath();
if (path == '') path = '.';
var resolved = await File(path).resolveSymbolicLinks();
print(resolved);
```

因为 `Uri.resolve` 会移除 `..` 路径段，这样做即可得到与 Windows 一致的行为。

在 Windows 上，如果尝试解析的符号链接的类型与其解析后所指向的文件系统对象的类型不匹配，返回的 Future 将以 [PathAccessException] 错误完成。

### resolveSymbolicLinksSync

```dart
String resolveSymbolicLinksSync()
```

解析某个文件系统对象相对于当前工作目录的路径。

解析路径上的所有符号链接，并解析所有 `..` 和 `.` 路径段。

[resolveSymbolicLinksSync] 使用操作系统原生的文件系统 API 来解析路径：在 Linux 和 OS X 上使用 `realpath` 函数，在 Windows 上使用 `GetFinalPathNameByHandle` 函数。如果该路径未指向任何已存在的文件系统对象，`resolveSymbolicLinksSync` 将抛出 `FileSystemException`。

在 Windows 上，`..` 路径段会在解析符号链接_之前_被解析；而在其他平台上，符号链接会先_解析为其目标_，之后再处理后面的 `..`。

为确保在所有平台上行为一致，应在调用 `resolveSymbolicLinksSync` 之前先解析 `..` 路径段。一种实现方式是使用 [Uri] 类：

```dart
var path = Uri.parse('.').resolveUri(Uri.file(input)).toFilePath();
if (path == '') path = '.';
var resolved = File(path).resolveSymbolicLinksSync();
print(resolved);
```

因为 `Uri.resolve` 会移除 `..` 路径段，这样做即可得到与 Windows 一致的行为。

在 Windows 上，符号链接被创建为文件链接或目录链接两者之一。尝试解析此类符号链接时，要求链接的类型与其所指向的文件系统对象的类型一致，否则将抛出 [PathAccessException]。

### stat

```dart
Future<FileStat> stat()
```

对 [path] 调用操作系统的 `stat()` 函数。

与 `FileStat.stat(this.path)` 等效。

返回一个 `Future<FileStat>` 对象，其中包含 `stat()` 返回的数据。

如果 [path] 是一个符号链接，则会先对其进行解析，并返回解析结果所指向文件的数据。

若调用失败，将以一个 [FileStat] 对象完成该 future，其 `.type` 被设为 [FileSystemEntityType.notFound]，其余字段无效。

### statSync

```dart
FileStat statSync()
```

同步对 [path] 调用操作系统的 `stat()` 函数。

与 `FileStat.statSync(this.path)` 等效。

返回一个 [FileStat] 对象，其中包含 `stat()` 返回的数据。

如果 [path] 是一个符号链接，则会先对其进行解析，并返回解析结果所指向文件的数据。

若调用失败，返回一个 [FileStat] 对象，其 `.type` 被设为 [FileSystemEntityType.notFound]，其余字段无效。

### watch

```dart
Stream<FileSystemEvent> watch({
  int events = FileSystemEvent.all,
  bool recursive = false,
})
```

开始监听此 [FileSystemEntity] 的变化。

其实现使用了各平台专属的、基于事件的 API 来接收文件系统通知，因此具体行为因平台而异。

- `Windows`：使用 `ReadDirectoryChangesW`。此实现仅支持监听目录，支持递归监听。
- `Linux`：使用 `inotify`。此实现同时支持监听文件和目录，不支持递归监听。注意：直接监听文件时，删除事件可能不会按预期触发。
- `OS X`：使用 [File System Events API](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/FSEvents_ProgGuide/TechnologyOverview/TechnologyOverview.html)。此实现同时支持监听文件和目录，支持递归监听。此 API 存在以下几个限制：

- 在调用 [watch] 方法_之前_不久发生的变化，仍可能出现在返回的 [Stream] 中。
- 在短时间内发生的多个变化，到达顺序可能是乱序的。
- 在同一目录中进行的多次变更，可能会被合并为单个 `FileSystemEvent`。

只有当返回的 [Stream] 被监听时，系统才会开始监听事件，而不是在调用 [watch] 时就开始。

返回值是一个永不结束的广播 [Stream]，只有在以下情况之一发生时才会停止：

- 该 [Stream] 被取消，例如通过在 [StreamSubscription] 上调用 `cancel`。
- 被监听的 [FileSystemEntity] 被删除。
- 系统监视器（System Watcher）意外退出。例如，在 `Windows` 上，当接收 `ReadDirectoryChangesW` 事件的缓冲区溢出时会发生这种情况。

使用 `events` 指定要监听的事件类型。可以将 [FileSystemEvent] 中的常量进行“或”运算来组合多种事件，默认值为 [FileSystemEvent.all]。

一次移动（move）事件可能会被报告为一对独立的删除事件和创建事件。
