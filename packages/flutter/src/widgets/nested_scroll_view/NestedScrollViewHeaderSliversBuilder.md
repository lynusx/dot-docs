---
title: NestedScrollViewHeaderSliversBuilder
slug: NestedScrollViewHeaderSliversBuilder-typedef
---

```dart
typedef NestedScrollViewHeaderSliversBuilder =
    List<Widget> Function(BuildContext context, bool innerBoxIsScrolled)
```

[NestedScrollView] 用于构建其头部的函数签名。

`innerBoxIsScrolled` 参数通常用于控制 [SliverAppBar.forceElevated] 属性，以确保应用栏显示阴影，因为在其他情况下它未必能感知到自己下方实际存在内容。
