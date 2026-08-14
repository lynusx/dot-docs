---
title: FlagProperty
slug: FlagProperty-class
---

根据 [value] 为 true 还是 false，描述取 [ifTrue] 或 [ifFalse] 的属性。

使用 [FlagProperty] 而非 [DiagnosticsProperty<bool>] 能让诊断信息的显示更加精炼。例如，对于一个通常为 true 的名为 `visible` 的属性，下面的代码在 `visible` 为 false 时会返回 "hidden"，为 true 时则不返回任何内容，而不像 `visible: true` 或 `visible: false` 那样直接显示布尔值。

{@tool snippet}

```dart
FlagProperty(
  'visible',
  value: true,
  ifFalse: 'hidden',
)
```

{@end-tool}
{@tool snippet}

如果直接显示布尔值无法清晰表达该属性值的含义，也应使用 [FlagProperty] 而非 [DiagnosticsProperty<bool>]。

```dart
FlagProperty(
  'inherit',
  value: inherit,
  ifTrue: '<all styles inherited>',
  ifFalse: '<no style specified>',
)
```

{@end-tool}

另请参阅：

- [ObjectFlagProperty]，提供类似的行为，用于描述 [value] 是否为 null。

## 构造函数

### new

```dart
FlagProperty(
  String name, {
  required bool? value,
  String? ifTrue,
  String? ifFalse,
  bool showName = false,
  Object? defaultValue,
  DiagnosticLevel level = DiagnosticLevel.info,
})
```

用给定的描述构造一个 FlagProperty。

[showName] 默认值为 false，因为通常 [ifTrue] 和 [ifFalse] 本身的描述已经足以表达含义，使得属性名显得多余。

## 实例属性

### ifFalse

属性值为 false 时使用的描述。

如果未指定，且 [value] 等于 false，则该属性的优先级 [level] 将为 [DiagnosticLevel.hidden]。

### ifTrue

属性 [value] 为 true 时使用的描述。

如果未指定，且 [value] 等于 true，则该属性的优先级 [level] 将为 [DiagnosticLevel.hidden]。
