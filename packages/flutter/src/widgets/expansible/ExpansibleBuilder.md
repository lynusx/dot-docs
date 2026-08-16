---
title: ExpansibleBuilder
slug: ExpansibleBuilder-typedef
---

```dart
typedef ExpansibleBuilder =
    Widget Function(
      BuildContext context,
      Widget header,
      Widget body,
      Animation<double> animation,
    )
```

利用某个 [Expansible] 组件的头部和主体来构建该组件的回调类型。

`header` 属性是 [Expansible.headerBuilder] 返回的头部。`body` 属性是 [Expansible.bodyBuilder] 返回、并包裹在 [Offstage] 中的主体，以便在 [Expansible] 折叠时隐藏该主体。

`animation` 属性暴露了底层的展开或折叠动画，[Expansible] 完全折叠时其值为 0，完全展开时其值为 1。可以用它来驱动与该展开/折叠动画同步的其他动画，例如旋转一个图标。

另请参阅：

- [Expansible.expansibleBuilder]，属于此类型。
