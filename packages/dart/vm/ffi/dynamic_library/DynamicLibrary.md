---
title: DynamicLibrary
slug: DynamicLibrary-class
---

一个动态加载的原生库。

动态加载的库是从符号到内存地址的映射，这些内存地址可以通过 [lookup] 访问。

## 构造函数

### codeAsset

```dart
DynamicLibrary.codeAsset(String assetId)
```

加载在构建钩子（build hook）中以 [assetId] 注册的代码资源（code asset）。

实验性功能：在 Dart 3.13 下的 Flutter 中尚不可用。

有关注册代码资源的信息，参见 [Build hooks](https://dart.dev/tools/hooks)。

如果该资源已静态链接到当前进程或可执行文件中，此调用仍可能成功，但此时 [lookup] 只对可动态查找的符号有效，且不支持 [close]。

用相同的 [assetId] 多次调用此函数只会加载该库一次。

### executable

```dart
DynamicLibrary.executable()
```

创建一个包含当前运行的可执行文件所有符号的 [DynamicLibrary]。

这在需要对静态库使用 dart:ffi 时很有用。

### open

```dart
DynamicLibrary.open(String path)
```

加载一个库文件并提供对其符号的访问。

[path] 必须指向一个可以成功加载的原生库文件。

用相同的 [path] 多次调用此函数（即使跨越不同的 isolate）也只会将该库加载到 DartVM 进程中一次。多次加载同一个库文件会得到相等（`==`）但不[identical]（不相同）的 [DynamicLibrary] 对象。

### process

```dart
DynamicLibrary.process()
```

创建一个持有所有全局符号的 [DynamicLibrary]。

任何当前以全局可见性加载的库（包括可执行文件本身）中的符号，都可以通过此库解析。

## 实例属性

### handle

无 setter
指向该动态库的不透明句柄。

类似于 [dlopen(3)](https://man7.org/linux/man-pages/man3/dlopen.3.html) 的返回值，可通过 FFI 调用作为 `dlopen` API 中其他函数的参数使用。

### hashCode

无 setter
[DynamicLibrary] 的哈希码仅取决于所加载的库。

## 实例方法

### close

```dart
void close()
```

关闭此动态库。

调用 [close] 之后，此库对象将无法再用于查找。此外，这一信息会转发给操作系统，如果当前进程中不再有对该库的引用，操作系统可能会将其卸载。

根据是否已打开了对该库的另一个引用，之前由 [lookup] 和 [DynamicLibraryExtension.lookupFunction] 返回的指针和函数可能会随之失效。

### lookup

```dart
Pointer<T> lookup(String symbolName)
```

在 [DynamicLibrary] 中查找一个符号，并返回其在内存中的地址。

功能类似于 [dlsym(3)](https://man7.org/linux/man-pages/man3/dlsym.3.html) 系统调用。

该符号必须由动态库提供。要检查该库是否提供此符号，请使用 [providesSymbol]。

### providesSymbol

```dart
bool providesSymbol(String symbolName)
```

检查此动态库是否提供具有给定名称的符号。

## 操作符

### ==

```dart
bool operator ==(Object other)
```

如果两个动态库加载的是同一个库，则它们相等。
