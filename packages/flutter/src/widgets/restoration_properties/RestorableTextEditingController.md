---
title: RestorableTextEditingController
slug: RestorableTextEditingController-class
---

一个知道如何存储和恢复 [TextEditingController] 的 [RestorableProperty]。

[TextEditingController] 可以通过 [value] 获取器访问。在状态恢复过程中，该属性会将 [TextEditingController.text] 恢复为收集所依据的恢复数据时它所具有的值。

## 构造函数

### new

```dart
RestorableTextEditingController({String? text})
```

创建一个 [RestorableTextEditingController]。

此构造函数会将空的 `text` 参数视为空字符串处理。

### fromValue

```dart
RestorableTextEditingController.fromValue(TextEditingValue value)
```

根据初始的 [TextEditingValue] 创建一个 [RestorableTextEditingController]。

此构造函数会将空的 `value` 参数视为 [TextEditingValue.empty] 处理。
