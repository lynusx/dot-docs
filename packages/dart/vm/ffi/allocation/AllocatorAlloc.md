---
title: AllocatorAlloc
slug: AllocatorAlloc-extension
---

[Allocator] 上的扩展，用于结合 [NativeType] 进行分配。

## 实例方法

### call

```dart
Pointer<T> call([int count = 1])
```

使用 [allocate] 分配 `sizeOf<T>() * count` 字节的内存。

```dart
// This allocates eight bytes, which is enough space for two Int32's.
allocator<Int32>(2);
```

调用此扩展方法时，[T] 必须是编译期常量类型。

如果要分配指定字节数，而不仅仅是 `sizeOf<T>()` 的整数倍，请使用 [allocate]；如果 [T] 不是常量类型，也请使用 [allocate]。正常使用时优先选用 [call]，只有在基于其他分配器实现 [Allocator] 时才使用 [allocate]。
