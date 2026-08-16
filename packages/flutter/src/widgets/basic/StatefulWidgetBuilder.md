---
title: StatefulWidgetBuilder
slug: StatefulWidgetBuilder-typedef
---

```dart
typedef StatefulWidgetBuilder =
    Widget Function(BuildContext context, StateSetter setState)
```

[StatefulBuilder] 所使用的构建器回调签名。

调用 `setState` 可安排 [StatefulBuilder] 重建。
