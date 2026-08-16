---
title: debugIsWidgetLocalCreation
slug: debugIsWidgetLocalCreation-function
---

```dart
bool debugIsWidgetLocalCreation(Widget widget)
```

如果某个 [Widget] 是用户创建的，则返回 true。

这是 `debugIsLocalCreationLocation` 的一个更快的变体，可在调试（debug）和性能分析（profile）构建中使用，但只适用于 [Widget]。
