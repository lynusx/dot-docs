---
title: ImmutableBuffer
slug: ImmutableBuffer-class
---

由引擎管理的一个只读字节缓冲区的句柄。

此对象的创建者负责在不再需要它时调用 [dispose]。

## 静态方法

### fromAsset

```dart
Future<ImmutableBuffer> fromAsset(String assetKey)
```

从键为 [assetKey] 的资源创建一个缓冲区。

如果该资源不存在，会抛出 [Exception]。

### fromFilePath

```dart
Future<ImmutableBuffer> fromFilePath(String path)
```

从路径为 [path] 的文件创建一个缓冲区。

如果该资源不存在，会抛出 [Exception]。

### fromUint8List

```dart
Future<ImmutableBuffer> fromUint8List(Uint8List list)
```

从一个 [Uint8List] 创建一份数据副本，供引擎内部使用。

## 实例属性

### debugDisposed

无设置器（no setter）
是否已调用过 [dispose]。

此属性只能在启用断言时使用，否则会抛出异常。

### length

无设置器（no setter）
底层数据的长度，单位为字节。

## 实例方法

### dispose

```dart
void dispose()
```

释放此对象占用的资源。调用此方法后，该对象将无法继续使用。

如果此对象分配的底层内存仍被另一个尚未释放的对象需要，该内存会在此调用之后继续保留。例如，一个尚未释放的 [ImageDescriptor] 即使自身已被释放，也可能仍持有对此缓冲区内存的引用。要释放该内存，必须释放所有可能仍持有它的资源。
