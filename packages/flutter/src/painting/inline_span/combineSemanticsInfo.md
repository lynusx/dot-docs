---
title: combineSemanticsInfo
slug: combineSemanticsInfo-function
---

```dart
List<InlineSpanSemanticsInformation> combineSemanticsInfo(
  List<InlineSpanSemanticsInformation> infoList,
)
```

在允许的情况下合并 _semanticsInfo 条目。

如果连续的行内 span 的 [InlineSpanSemanticsInformation.requiresOwnNode] 均返回 false，则可以将它们合并。
