---
title: debugAssertAllRenderVarsUnset
slug: debugAssertAllRenderVarsUnset-function
---

```dart
bool debugAssertAllRenderVarsUnset(
  String reason, {
  bool debugCheckIntrinsicSizesOverride = false,
})
```

如果 rendering 库中所有调试变量均未被修改，则返回 true。

测试框架使用此函数来确保调试变量没有被意外修改。

完整列表请参阅 [rendering 库](rendering/rendering-library.html)。

可以提供 `debugCheckIntrinsicSizesOverride` 参数来覆盖 [debugCheckIntrinsicSizes] 的期望值。（之所以存在这个参数，是因为测试框架本身在某些情况下会覆盖此值。）
