---
title: ExpansibleComponentBuilder
slug: ExpansibleComponentBuilder-typedef
---

```dart
typedef ExpansibleComponentBuilder =
    Widget Function(BuildContext context, Animation<double> animation)
```

返回某个 [Expansible] 的头部或主体的回调类型。

`animation` 属性暴露了底层的展开或折叠动画，[Expansible] 完全折叠时其值为 0，完全展开时其值为 1。可以用它来驱动与该展开/折叠动画同步的其他动画，例如旋转一个图标。

另请参阅：

- [Expansible.headerBuilder]，属于此类型。
- [Expansible.bodyBuilder]，同样属于此类型。
