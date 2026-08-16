---
title: GenerateAppTitle
slug: GenerateAppTitle-typedef
---

```dart
typedef GenerateAppTitle = String Function(BuildContext context)
```

[WidgetsApp.onGenerateTitle] 的函数签名。

用于生成应用的 [Title.title] 的值，设备会使用它向用户标识该应用。`context` 中包含 [WidgetsApp] 的 [Localizations] 组件，因此该方法可用于生成本地化的标题。

该函数不能返回 null。
