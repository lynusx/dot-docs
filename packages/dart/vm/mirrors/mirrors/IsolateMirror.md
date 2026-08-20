---
title: IsolateMirror
slug: IsolateMirror-class
---

[IsolateMirror] 反映一个 Isolate。

## 实例属性

### debugName

no setter
在调试消息中用于指代该 Isolate 的唯一名称。

### isCurrent

no setter
此镜像是否反映当前正在运行的 Isolate。

### rootLibrary

no setter
所反映 Isolate 的根库。

## 实例方法

### loadUri

```dart
Future<LibraryMirror> loadUri(Uri uri)
```

将给定 URI 处的库加载到此 Isolate 中。

警告：强烈建议尽可能改用 Isolate.spawnUri。IsolateMirror.loadUri 只应在需要与动态加载的代码进行同步通信或共享状态时使用。

如果具有相同规范化 URI 的库已经加载过，将返回已有的库（该 Isolate 不会重新加载该库的新副本）。

此行为类似于根库中出现的 import 语句的行为，区别在于根库的导入作用域不会因此改变。

## 操作符

### ==

```dart
bool operator ==(Object other)
```

判断 [other] 是否与此镜像反映的是同一个 Isolate 的 [IsolateMirror]。

当且仅当满足以下条件时相等：

1. [other] 是同一种类的镜像，且 2. 此镜像所反映的 Isolate 与 [other] 所反映的 Isolate 是同一个 Isolate。
