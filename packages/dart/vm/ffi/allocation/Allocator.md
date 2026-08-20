---
title: Allocator
slug: Allocator-class
---

管理原生堆上的内存。

分配内存时，建议直接将此分配器作为函数调用（详见 [AllocatorAlloc.call]）。

此接口只提供 [allocate] 方法用于分配一块字节，以及 [free] 方法用于再次释放该块。具体实现只需提供这两个方法即可，[AllocatorAlloc.call] 扩展方法就是基于这两个底层操作定义的。

下面这个例子展示了一个包装其他分配器、用于统计分配次数的分配器：

```dart
class CountingAllocator implements Allocator {
  final Allocator _wrappedAllocator;
  int _totalAllocations = 0;
  int _nonFreedAllocations = 0;

  CountingAllocator([Allocator? allocator])
      : _wrappedAllocator = allocator ?? calloc;

  int get totalAllocations => _totalAllocations;

  int get nonFreedAllocations => _nonFreedAllocations;

  @override
  Pointer<T> allocate<T extends NativeType>(int byteCount, {int? alignment}) {
    final result =
        _wrappedAllocator.allocate<T>(byteCount, alignment: alignment);
    _totalAllocations++;
    _nonFreedAllocations++;
    return result;
  }

  @override
  void free(Pointer<NativeType> pointer) {
    _wrappedAllocator.free(pointer);
    _nonFreedAllocations--;
  }
}
```

## 构造函数

### _

```dart
Allocator._()
```

此接口设计用于被实现（implement），而不是被继承（extend）或混入（mixin）。

## 实例方法

### allocate

```dart
Pointer<T> allocate(int byteCount, {int? alignment})
```

在原生堆上分配 [byteCount] 字节的内存。

如果提供了 [alignment]，分配的内存至少会按 [alignment] 字节对齐。

要分配 `sizeOf<T>()` 的整数倍字节，请直接将分配器作为函数调用：`allocator<T>(count)`（详见 [AllocatorAlloc.call]）。

```dart
// This allocates two bytes. If you intended two Int32's, this is an
// error.
allocator.allocate<Int32>(2);

// This allocates eight bytes, which is enough space for two Int32's.
// However, this is not the idiomatic way.
allocator.allocate<Int32>(sizeOf<Int32>() * 2);

// The idiomatic way to allocate space for two Int32 is to call the
// allocator directly as a function.
allocator<Int32>(2);
```

如果字节数或对齐要求无法满足，会抛出 [ArgumentError]。

### free

```dart
void free(Pointer pointer)
```

释放在原生堆上分配的内存。

如果 [pointer] 所指向的内存无法释放，会抛出 [ArgumentError]。
