---
title: ImmutableBuffer
slug: ImmutableBuffer-class
---

A handle to a read-only byte buffer that is managed by the engine.

The creator of this object is responsible for calling [dispose] when it is no longer needed.

## 静态方法

### fromAsset

```dart
Future<ImmutableBuffer> fromAsset(String assetKey)
```

Create a buffer from the asset with key [assetKey].

Throws an [Exception] if the asset does not exist.

### fromFilePath

```dart
Future<ImmutableBuffer> fromFilePath(String path)
```

Create a buffer from the file with [path].

Throws an [Exception] if the asset does not exist.

### fromUint8List

```dart
Future<ImmutableBuffer> fromUint8List(Uint8List list)
```

Creates a copy of the data from a [Uint8List] suitable for internal use in the engine.

## 实例属性

### debugDisposed
no setter
Whether [dispose] has been called.

This must only be used when asserts are enabled. Otherwise, it will throw.

### length
no setter
The length, in bytes, of the underlying data.

## 实例方法

### dispose

```dart
void dispose()
```

Release the resources used by this object. The object is no longer usable after this method is called.

The underlying memory allocated by this object will be retained beyond this call if it is still needed by another object that has not been disposed. For example, an [ImageDescriptor] that has not been disposed may still retain a reference to the memory from this buffer even if it has been disposed. Freeing that memory requires disposing all resources that may still hold it.

