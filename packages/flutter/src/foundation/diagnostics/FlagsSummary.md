---
title: FlagsSummary
slug: FlagsSummary-class
---

对多个属性的汇总，指示每个属性是否存在（非 null）或缺失（null）。

[value] 的每个条目都以其键来描述。最终的描述会是所有非 null 条目的键的列表。

[ifEmpty] 描述整个 [value] 集合在不包含任何非 null 条目时的情况。如果省略 [ifEmpty]，当 [value] 不包含任何非 null 条目时，[level] 将为 [DiagnosticLevel.hidden]。

这类诊断属性通常用于不透明的值（如闭包），此时展示实际对象的意义存疑，而报告该值是否存在则更有用得多。

另请参阅：

- [ObjectFlagProperty]，提供类似的功能，但只接受一个标志，如果只有一个条目则优先使用它。
- [IterableProperty]，提供类似的功能，用于描述一组对象集合的值。

## 构造函数

### new

```dart
FlagsSummary(
  String? name,
  T? value, {
  String? ifEmpty,
  bool showName,
  bool showSeparator,
  DiagnosticLevel level,
})
```

为多个属性创建一个汇总，指示每个属性是否存在（非 null）或缺失（null）。

[value]、[showName]、[showSeparator] 和 [level] 参数均不能为 null。

## 实例属性

### level

override
no setter
诊断信息的优先级，用于控制哪些诊断信息应被显示和过滤。

如果 [ifEmpty] 为 null，且 [value] 不包含任何非 null 条目，则返回级别 [DiagnosticLevel.hidden]。
