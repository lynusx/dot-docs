---
title: debugAssertAllFoundationVarsUnset
slug: debugAssertAllFoundationVarsUnset-function
---

```dart
bool debugAssertAllFoundationVarsUnset(
  String reason, {
  DebugPrintCallback debugPrintOverride = debugPrintThrottled,
})
```

若 foundation 库的调试变量均未被更改，则返回 true。

测试框架使用此函数来确保调试变量没有被意外更改。

可以指定 `debugPrintOverride` 参数，以表明 [debugPrint] 变量的预期值。这对于自行覆盖了 [debugPrint] 的测试框架很有用，可用来检查其自定义值没有被测试覆盖。

完整列表请参阅 [foundation 库](foundation/foundation-library.html)。
