---
title: debugAssertAllPaintingVarsUnset
slug: debugAssertAllPaintingVarsUnset-function
---

```dart
bool debugAssertAllPaintingVarsUnset(
  String reason, {
  bool debugDisableShadowsOverride = false,
})
```

如果 painting 库中的调试变量均未被更改，则返回 true。

测试框架用此函数确保调试变量没有被无意中更改。

完整列表参阅 [the painting library](painting/painting-library.html)（painting 库）。

可提供 `debugDisableShadowsOverride` 参数来覆盖 [debugDisableShadows] 的预期值。（之所以存在这个参数，是因为测试框架自身在某些情况下会覆盖该值。）
