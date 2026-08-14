---
title: AsyncValueGetter
slug: AsyncValueGetter-typedef
---

```dart
typedef AsyncValueGetter<T> = Future<T> Function()
```

用于按需异步上报一个值的回调函数签名。

另请参阅：

- [ValueGetter]，此签名的同步版本。
- [AsyncValueSetter]，此签名对应的设置器（setter）版本。
