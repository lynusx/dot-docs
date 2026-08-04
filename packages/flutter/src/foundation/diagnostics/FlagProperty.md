---
title: FlagProperty
slug: FlagProperty-class
---

Property where the description is either [ifTrue] or [ifFalse] depending on whether [value] is true or false.

Using [FlagProperty] instead of [DiagnosticsProperty<bool>] can make diagnostics display more polished. For example, given a property named `visible` that is typically true, the following code will return 'hidden' when `visible` is false and nothing when visible is true, in contrast to `visible: true` or `visible: false`.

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

[FlagProperty] should also be used instead of [DiagnosticsProperty<bool>] if showing the bool value would not clearly indicate the meaning of the property value.

```dart
FlagProperty(
  'inherit',
  value: inherit,
  ifTrue: '<all styles inherited>',
  ifFalse: '<no style specified>',
)
```
{@end-tool}

See also:

- [ObjectFlagProperty], which provides similar behavior describing whether a [value] is null.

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

Constructs a FlagProperty with the given descriptions with the specified descriptions.

[showName] defaults to false as typically [ifTrue] and [ifFalse] should be descriptions that make the property name redundant.

## 实例属性

### ifFalse
Description to use if the property value is false.

If not specified and [value] equals false, the property's priority [level] will be [DiagnosticLevel.hidden].

### ifTrue
Description to use if the property [value] is true.

If not specified and [value] equals true the property's priority [level] will be [DiagnosticLevel.hidden].

