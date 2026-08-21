---
title: MaterialPropertyResolver
slug: MaterialPropertyResolver-typedef
---

```dart
@Deprecated(
  'Use WidgetPropertyResolver instead. '
  'Moved to the Widgets layer to make code available outside of Material. '
  'This feature was deprecated after v3.19.0-0.3.pre.',
)
typedef MaterialPropertyResolver<T> = WidgetPropertyResolver<T>
```

用于根据给定的一组状态返回类型为 `T` 的值的函数签名。

另请参阅：

- [WidgetPropertyResolver]，`MaterialPropertyResolver` 的非 Material 形式，可与 `MaterialPropertyResolver` 互换使用。
