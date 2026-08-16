---
title: ValueWidgetBuilder
slug: ValueWidgetBuilder-typedef
---

```dart
typedef ValueWidgetBuilder<T> =
    Widget Function(BuildContext context, T value, Widget? child)
```

给定某个 [ValueListenable<T>] 的具体值时构建 [Widget]。

若提供给 [ValueListenableBuilder] 的 `child` 参数不为空，同一个 `child` 组件会被传回此 [ValueWidgetBuilder]，通常应将其纳入返回的组件树中。

另请参阅：

- [ValueListenableBuilder]，一个每当 [ValueListenable] 的值发生变化时都会调用此构建器的组件。
