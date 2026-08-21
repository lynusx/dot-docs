---
title: InputCounterWidgetBuilder
slug: InputCounterWidgetBuilder-typedef
---

```dart
typedef InputCounterWidgetBuilder =
    Widget? Function(
      BuildContext context, {
      required int currentLength,
      required int? maxLength,
      required bool isFocused,
    })
```

[TextField.buildCounter] 回调的函数签名。
