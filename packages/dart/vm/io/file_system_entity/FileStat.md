---
title: FileStat
slug: FileStat-class
---

对文件系统对象调用 POSIX `stat()` 函数所得到的结果。

这是一个不可变对象，表示 `stat()` 调用返回值的快照。

## 静态方法

### stat

```dart
Future<FileStat> stat(String path)
```

对 [path] 异步调用操作系统的 `stat()` 函数（或等效函数）。

如果 [path] 是一个符号链接，则会先对其进行解析，并返回解析结果所指向文件的数据。

返回一个 [Future]，其完成结果与 [statSync] 相同。

### statSync

```dart
FileStat statSync(String path)
```

对 [path] 调用操作系统的 `stat()` 函数（或等效函数）。

如果 [path] 是一个符号链接，则会先对其进行解析，并返回解析结果所指向文件的数据。

返回一个 [FileStat] 对象，其中包含 `stat()` 返回的数据。若调用失败，则返回一个 [FileStat] 对象，其 [FileStat.type] 被设为 [FileSystemEntityType.notFound]，其余字段无效。

## 实例属性

### accessed

文件系统对象数据最后一次被访问的时间。

在 Windows 平台上，此时间的精度可能只有 1 天，且可能有长达一小时的误差。

### changed

文件系统对象数据或元数据最后一次发生更改的时间。

在 Windows 平台上，此值实际为文件的创建时间。

### mode

文件系统对象的模式（mode）。

权限信息编码在该数值的低 16 位中，可通过 [modeString] 获取器解码得到。

### modified

文件系统对象数据最后一次发生更改的时间。

### size

文件系统对象的大小。

### type

底层文件系统对象的类型。

若 [stat] 或 [statSync] 调用失败，则为 [FileSystemEntityType.notFound]。

## 实例方法

### modeString

```dart
String modeString()
```

以人类可读的字符串形式表示模式值。

该字符串格式为 “rwxrwxrwx”，反映了用户、群组以及其他用户对该文件系统对象的读、写、执行权限，缺失的权限用 “-” 代替对应字母。额外的权限位可能会以在模式字符串前添加 “(suid)”、“(guid)” 和/或 “(sticky)” 的形式表示。
