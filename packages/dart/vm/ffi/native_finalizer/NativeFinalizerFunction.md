---
title: NativeFinalizerFunction
slug: NativeFinalizerFunction-typedef
---

```dart
typedef NativeFinalizerFunction =
    NativeFunction<Void Function(Pointer<Void> token)>
```

The native function type for [NativeFinalizer]s.

A [NativeFinalizer]'s `callback` should have the C `void nativeFinalizer(void* token)` type.

