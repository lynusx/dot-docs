---
title: ObjectFlagProperty
slug: ObjectFlagProperty-class
---

此属性关注的重要诊断信息主要是 [value] 是否存在（非 null）或缺失（null），而不是该属性的实际值本身。

[ifPresent] 和 [ifNull] 字符串分别描述属性 [value] 非 null 和为 null 时的情况。如果省略 [ifPresent] 或 [ifNull] 其中之一，则表示 [value] 分别为非 null 或 null 时，[level] 应为 [DiagnosticLevel.hidden]。

这类诊断属性通常用于不透明的值（如闭包），此时展示实际对象的意义存疑，而报告该值是否存在则更有用得多。

另请参阅：

- [FlagsSummary]，提供类似的功能，但可以在同一个名称下接受多个标志，如果有多个值可以归入同一类别（例如 "listeners"），优先使用它。
- [FlagProperty]，提供类似的功能，用于描述 [value] 是 true 还是 false。

## 构造函数

### new

```dart
ObjectFlagProperty(
  String? name,
  T? value, {
  String? ifPresent,
  String? ifNull,
  bool showName = false,
  DiagnosticLevel level,
})
```

为可能存在（非 null）或缺失（null），但其确切值的 [Object.toString] 表示形式不够直观（例如回调函数）的值创建诊断属性。

[ifPresent] 或 [ifNull] 中至少有一个必须非 null。

### has

```dart
ObjectFlagProperty.has(String? name, T? value, {DiagnosticLevel level})
```

用于描述该属性是否有值的简写构造函数。

仅在给属性名加上前缀 "has" 能构成一个合适的标志名称时才使用。

## 实例属性

### ifPresent

属性 [value] 不为 null 时使用的描述。

如果属性 [value] 不为 null，且 [ifPresent] 为 null，则该属性的 [level] 为 [DiagnosticLevel.hidden]，并使用父类的描述。
