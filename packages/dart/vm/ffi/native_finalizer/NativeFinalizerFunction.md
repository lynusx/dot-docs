---
title: NativeFinalizerFunction
slug: NativeFinalizerFunction-typedef
---

```dart
typedef NativeFinalizerFunction =
    NativeFunction<Void Function(Pointer<Void> token)>
```

[NativeFinalizer] 所使用的原生函数类型。

[NativeFinalizer] 的 `callback` 应具有 C 语言中 `void nativeFinalizer(void* token)` 的类型。
