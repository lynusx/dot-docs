---
title: EnumProperty
slug: EnumProperty-class
---

值为 [Enum] 类型的 [DiagnosticsProperty]。

显示枚举值时会去掉枚举类名。例如：[HitTestBehavior.deferToChild] 显示为 `deferToChild`。

此类可用于枚举，返回该枚举的 name 获取器的值；也可用于可空属性，此时 null 值表示为 `null`。

另请参阅：

- [DiagnosticsProperty]，介绍了所有 [DiagnosticsProperty] 通用的命名参数。

## 构造函数

### new

```dart
EnumProperty(
  String? name,
  T? value, {
  Object? defaultValue,
  DiagnosticLevel level,
})
```

创建一个用于显示枚举的诊断属性。

[level] 参数也不能为 null。
