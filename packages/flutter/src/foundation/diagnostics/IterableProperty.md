---
title: IterableProperty
slug: IterableProperty-class
---

此属性的 [value] 为 `Iterable<T>` 类型，可使用不同的 [DiagnosticsTreeStyle] 自定义渲染方式。

如果 [style] 为 [DiagnosticsTreeStyle.singleLine]，该可迭代对象会以逗号分隔的列表形式描述；否则会以换行分隔的列表形式描述。

## 构造函数

### new

```dart
IterableProperty(
  String? name,
  T? value, {
  Object? defaultValue,
  String? ifNull,
  String? ifEmpty = '[]',
  DiagnosticsTreeStyle? style,
  bool showName,
  bool showSeparator,
  DiagnosticLevel level,
})
```

创建一个用于可迭代对象（例如列表）的诊断属性。

[ifEmpty] 参数用于指示元素个数为 0 的可迭代对象 [value] 应如何显示。如果 [ifEmpty] 等于 null，则表示空的可迭代对象 [value] 不值得显示，这与 [defaultValue] 用于表示某个具体值不值得显示的方式类似。

## 实例属性

### level

override
no setter
诊断信息的优先级，用于控制哪些诊断信息应被显示和过滤。

如果 [ifEmpty] 为 null，且 [value] 是一个空的 [Iterable]，则返回级别 [DiagnosticLevel.fine]，这与 [ObjectFlagProperty] 在 [ifNull] 为 null 且 [value] 为 null 时的处理方式类似。
