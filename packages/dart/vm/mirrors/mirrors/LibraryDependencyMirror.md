---
title: LibraryDependencyMirror
slug: LibraryDependencyMirror-class
---

反映一个 import 或 export 声明的镜像。

## 实例属性

### combinators

no setter
返回该 import/export 声明上的 show/hide 组合器列表。

### isDeferred

no setter
如果此依赖是延迟加载（deferred）的 import，返回 true，否则返回 false。

### isExport

no setter
如果此依赖是一个 export，则为 `true`。

### isImport

no setter
如果此依赖是一个 import，则为 `true`。

### location

no setter
返回此 import/export 声明的源代码位置。

### prefix

no setter
如果这是一个带前缀的 import，则返回该前缀，否则返回 `null`。

### sourceLibrary

no setter
返回导入或导出 [targetLibrary] 的那个库的库镜像。

### targetLibrary

no setter
返回被导入或导出的库的库镜像；如果该库尚未加载，则返回 null。

## 实例方法

### loadLibrary

```dart
Future<LibraryMirror> loadLibrary()
```

返回一个 future，当被导入或导出的库加载完成后，该 future 会以该库的库镜像完成；如果该库尚未加载，则会触发对该库的加载。
