---
title: debugMaybeDispatchCreated
slug: debugMaybeDispatchCreated-function
---

```dart
bool debugMaybeDispatchCreated(
  String flutterLibrary,
  String className,
  Object object,
)
```

若内存分配跟踪已启用，则派发 Flutter 对象创建事件。

此方法不是 FlutterMemoryAllocations 的成员，因为在内存分配跟踪被禁用时，[FlutterMemoryAllocations] 不应增加 Flutter 应用的体积。

[flutterLibrary] 参数是声明该对象所在 Flutter 库的名称，例如 widgets.dart 对应 `'widgets'`。

只应在 assert 内部调用，且仅限于 Flutter 框架内部使用。

返回 true，以便更容易将其包装进 `assert` 中。
