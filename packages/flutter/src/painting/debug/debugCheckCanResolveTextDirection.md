---
title: debugCheckCanResolveTextDirection
slug: debugCheckCanResolveTextDirection-function
---

```dart
bool debugCheckCanResolveTextDirection(
  TextDirection? direction,
  String target,
)
```

断言给定的 [TextDirection] 不为 null。

供 painting 库中需要 [TextDirection] 来解析其属性的类使用，例如 [BorderRadiusDirectional]。

如果禁用了断言，则不执行任何操作。始终返回 true。

另请参阅：

- [debugCheckHasDirectionality]，一个类似的 widgets 库层面的函数。
