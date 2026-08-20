---
title: MirrorSystem
slug: MirrorSystem-class
---

[MirrorSystem] 是用于反映一组相关联的库的主要接口。

在运行时，每个正在运行的 Isolate 都有一个独立的 [MirrorSystem]。

也可以让 [MirrorSystem] 表示一组尚未运行的库，比如在编译期。在这种情况下，所有可用的反射功能都会得到支持，但运行时相关的功能（例如调用某个函数或检查某个变量的内容）会在运行时动态失败。

## 静态方法

### getName

```dart
String getName(Symbol symbol)
```

返回 [symbol] 的名称。

### getSymbol

```dart
Symbol getSymbol(String name, [LibraryMirror? library])
```

返回 [name] 对应的符号（symbol）。

如果 [library] 不是 [LibraryMirror]，或者 [name] 是私有标识符而 [library] 为 `null`，则抛出 [ArgumentError]。如果 [name] 是私有标识符，返回的符号将相对于 [library]。

以下内容为非规范性说明：

使用此方法可能会导致输出体积增大。如果可能，请优先使用 [Symbol] 的 const 构造函数或符号字面量。

## 实例属性

### dynamicType

no setter
反映 [:dynamic:] 类型的镜像。

### isolate

no setter
反映与此 [MirrorSystem] 关联的 Isolate 的镜像。

如果此镜像系统未在运行，此值可能为 null。

### libraries

no setter
镜像系统已知的所有库，按 URI 索引。

返回一个以 [LibraryMirror.uri] 为键的不可修改的库映射。

对于运行时镜像系统，只包含当前已加载的库；随着库的不断加载，重复调用此方法可能返回不同的映射。

### neverType

no setter
反映 [:Never:] 类型的镜像。

### voidType

no setter
反映 [:void:] 类型的镜像。

## 实例方法

### findLibrary

```dart
LibraryMirror findLibrary(Symbol libraryName)
```

如果存在名为 [libraryName] 的唯一库，返回该库。

如果不存在唯一的库，则抛出错误。
