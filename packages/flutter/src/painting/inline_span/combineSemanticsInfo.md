---
title: combineSemanticsInfo
slug: combineSemanticsInfo-function
---

```dart
List<InlineSpanSemanticsInformation> combineSemanticsInfo(
  List<InlineSpanSemanticsInformation> infoList,
)
```

Combines _semanticsInfo entries where permissible.

Consecutive inline spans can be combined if their [InlineSpanSemanticsInformation.requiresOwnNode] return false.

