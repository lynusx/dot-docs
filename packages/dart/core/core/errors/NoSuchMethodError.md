---
title: NoSuchMethodError
slug: NoSuchMethodError-class
---

无效的函数或方法调用引发的错误。

当动态函数或方法调用向被调用的函数提供了无效的类型参数或参数列表时抛出。对于非动态调用，静态类型检查会阻止此类无效参数的出现。

也会由 [Object.noSuchMethod] 的默认实现抛出。

## 构造函数

### withInvocation

```dart
NoSuchMethodError.withInvocation(Object? receiver, Invocation invocation)
```

创建一个对应失败方法调用的 [NoSuchMethodError]。

[receiver] 是该方法调用的接收者，即尝试调用该方法所针对的对象。

[invocation] 表示失败的方法调用，不应为 `null`。
