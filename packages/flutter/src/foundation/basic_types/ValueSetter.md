---
title: ValueSetter
slug: ValueSetter-typedef
---

```dart
typedef ValueSetter<T> = void Function(T value)
```

回调函数的签名，用于报告某个值已被设置。

此签名与 [ValueChanged] 相同，但用于即使底层的值未发生变化、回调也会被调用的场景。例如，服务扩展（service extension）使用此回调，因为无论给定的值是否是新值，只要该扩展被调用并传入一个值，它就会调用该回调。

另请参阅：

- [ValueGetter]，此签名对应的获取器版本。
- [AsyncValueSetter]，此签名的异步版本。
