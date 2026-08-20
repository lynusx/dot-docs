---
title: Link
slug: Link-class
---

对文件系统链接的引用。

## 构造函数

### new

```dart
Link(String path)
```

创建一个 Link 对象。

### fromUri

```dart
Link.fromUri(Uri uri)
```

创建一个 [Link] 对象。

如果 [path] 是相对路径，使用时会将其解释为相对于当前工作目录（参见 [Directory.current]）的路径。

如果 [path] 是绝对路径，则不受当前工作目录变化的影响。

## 实例属性

### absolute

no setter
一个 [Link] 实例，其路径是此 [Link] 的绝对路径。

绝对路径的计算方式为：在相对路径前加上当前工作目录；若本身已是绝对路径，则原样返回。

## 实例方法

### create

```dart
Future<Link> create(String target, {bool recursive = false})
```

在文件系统中创建一个符号链接。

创建的链接会指向 [target] 所在的路径，无论该路径是否存在。

返回一个 `Future<Link>`，在链接创建完成后以该链接完成。如果链接路径已经存在，此 future 将以错误完成。

若 [recursive] 为 `false`（默认值），只有当其路径中的所有目录都已存在时才会创建链接。若 [recursive] 为 `true`，则会先创建所有不存在的父路径。[target] 路径中的目录不受影响，除非它们同时也位于 [path] 中。

在 Windows 平台上，此调用会创建一个真正的符号链接，而非联接（junction）。Windows 将指向文件的链接和指向目录的链接视为两种不同且不可互换的链接类型。每个链接要么是文件链接，要么是目录链接，其类型在链接创建时确定，此后在大多数情况下该链接会被当作文件或目录对待。操作这两种链接需要使用不同的 Win32 API 调用，例如删除文件链接要使用 `DeleteFile` 函数，而删除目录链接则必须使用 `RemoveDirectory`。

如果 [target] 存在，创建的 Windows 符号链接类型会与 [target] 的类型一致，否则会创建文件链接。此后即使 [target] 被替换为不同类型的对象，已创建链接的类型也不会随之改变，但此时该链接将无法被 [resolveSymbolicLinks] 解析。

要在 Windows 上创建符号链接，必须以管理员模式运行 Dart，或者系统已启用开发者模式，否则进行此调用时会抛出 [FileSystemException]，其错误码（errno）为 `ERROR_PRIVILEGE_NOT_HELD`。

在其他平台上，会使用 POSIX 的 `symlink()` 调用创建一个内容为字符串 [target] 的符号链接。如果 [target] 是相对路径，则会将其解释为相对于该链接所在目录的路径。

### createSync

```dart
void createSync(String target, {bool recursive = false})
```

在文件系统中创建一个符号链接。

创建的链接会指向 [target] 所在的路径，无论该路径是否存在。

如果链接路径已经存在，将抛出异常。

若 [recursive] 为 `false`（默认值），只有当其路径中的所有目录都已存在时才会创建链接。若 [recursive] 为 `true`，则会先创建所有不存在的父路径。[target] 路径中的目录不受影响，除非它们同时也位于 [path] 中。

在 Windows 平台上，此调用会创建一个真正的符号链接，而非联接（junction）。Windows 将指向文件的链接和指向目录的链接视为两种不同且不可互换的链接类型。每个链接要么是文件链接，要么是目录链接，其类型在链接创建时确定，此后在大多数情况下该链接会被当作文件或目录对待。操作这两种链接需要使用不同的 Win32 API 调用，例如删除文件链接要使用 `DeleteFile` 函数，而删除目录链接则必须使用 `RemoveDirectory`。

如果 [target] 存在，创建的 Windows 符号链接类型会与 [target] 的类型一致，否则会创建文件链接。此后即使 [target] 被替换为不同类型的对象，已创建链接的类型也不会随之改变，但此时该链接将无法被 [resolveSymbolicLinks] 解析。

要在 Windows 上创建符号链接，必须以管理员模式运行 Dart，或者系统已启用开发者模式，否则进行此调用时会抛出 [FileSystemException]，其错误码（errno）为 `ERROR_PRIVILEGE_NOT_HELD`。

在其他平台上，会使用 POSIX 的 `symlink()` 调用创建一个内容为字符串 [target] 的符号链接。如果 [target] 是相对路径，则会将其解释为相对于该链接所在目录的路径。

### delete

```dart
Future<FileSystemEntity> delete({bool recursive = false})
```

删除此 [Link]。

若 [recursive] 为 `false`：

- 如果 [path] 对应一个链接，则删除该路径。否则，[delete] 将以 [FileSystemException] 完成。

若 [recursive] 为 `true`：

- 无论类型如何，都会删除 [path] 处的 [FileSystemEntity]。如果 [path] 对应一个文件或链接，则删除该文件或链接。如果 [path] 对应一个目录，则该目录及其所有子目录和文件都会被删除。递归删除时不会跟随链接，只会删除链接本身，而不会删除其目标。这一行为使得 [delete] 可用于无条件删除任意文件系统对象。

如果此 [Link] 无法被删除，[delete] 将以 [FileSystemException] 完成。

### deleteSync

```dart
void deleteSync({bool recursive = false})
```

同步删除此 [Link]。

若 [recursive] 为 `false`：

- 如果 [path] 对应一个链接，则删除该路径。否则，[delete] 将抛出 [FileSystemException]。

若 [recursive] 为 `true`：

- 无论类型如何，都会删除 [path] 处的 [FileSystemEntity]。如果 [path] 对应一个文件或链接，则删除该文件或链接。如果 [path] 对应一个目录，则该目录及其所有子目录和文件都会被删除。递归删除时不会跟随链接，只会删除链接本身，而不会删除其目标。这一行为使得 [delete] 可用于无条件删除任意文件系统对象。

如果此 [Link] 无法被删除，[delete] 将抛出 [FileSystemException]。

### rename

```dart
Future<Link> rename(String newPath)
```

重命名此链接。

返回一个 `Future<Link>`，以重命名后链接对应的 [Link] 完成。

如果 [newPath] 指向一个已存在的文件或链接，会先移除该对象。如果 [newPath] 指向一个已存在的目录，此 future 将以 [FileSystemException] 完成。

### renameSync

```dart
Link renameSync(String newPath)
```

同步重命名此链接。

返回重命名后链接对应的 [Link] 实例。

如果 [newPath] 指向一个已存在的文件或链接，会先移除该对象。如果 [newPath] 指向一个已存在的目录，则会抛出 [FileSystemException]。

### target

```dart
Future<String> target()
```

获取该链接的目标。

返回一个 future，以指向目标的路径完成。

如果返回的目标是相对路径，则该路径相对于该链接所在的目录。

如果该链接不存在，或该对象并非链接，此 future 将以 [FileSystemException] 完成。

### targetSync

```dart
String targetSync()
```

同步获取该链接的目标。

返回指向目标的路径。

如果返回的目标是相对路径，则该路径相对于该链接所在的目录。

如果该链接不存在，或该对象并非链接，将抛出 [FileSystemException]。

### update

```dart
Future<Link> update(String target)
```

更新一个已存在的链接。

删除 [path] 处已存在的链接，并使用 [create] 创建一个指向 [target] 的新链接。

返回一个 future：若成功，则以此 `Link` 完成；若 [path] 处不存在链接，则以 [PathNotFoundException] 完成；也可能以 [delete] 或 [create] 可能抛出的任何 [FileSystemException] 完成。

### updateSync

```dart
void updateSync(String target)
```

同步更新一个已存在的链接。

删除 [path] 处已存在的链接，并使用 [createSync] 创建一个指向 [target] 的新链接。如果原链接不存在，将抛出 [PathNotFoundException]；也可能抛出 [deleteSync] 或 [createSync] 可能抛出的任何 [FileSystemException]。
