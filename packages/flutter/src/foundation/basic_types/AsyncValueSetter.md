---
title: AsyncValueSetter
slug: AsyncValueSetter-typedef
---

```dart
typedef AsyncValueSetter<T> = Future<void> Function(T value)
```

用于上报某个值已被设置、并返回一个在该值保存完成时完成的 [Future] 的回调函数签名。

另请参阅：

- [ValueSetter]，此签名的同步版本。
- [AsyncValueGetter]，此签名对应的获取器（getter）版本。
