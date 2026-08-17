---
title: TextInputFormatFunction
slug: TextInputFormatFunction-typedef
---

```dart
typedef TextInputFormatFunction =
    TextEditingValue Function(
      TextEditingValue oldValue,
      TextEditingValue newValue,
    )
```

通过 [TextInputFormatter.withFunction] 创建自定义 [TextInputFormatter] 简写形式时所需的函数签名。

