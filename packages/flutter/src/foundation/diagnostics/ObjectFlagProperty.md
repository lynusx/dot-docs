---
title: ObjectFlagProperty
slug: ObjectFlagProperty-class
---

A property where the important diagnostic information is primarily whether the [value] is present (non-null) or absent (null), rather than the actual value of the property itself.

The [ifPresent] and [ifNull] strings describe the property [value] when it is non-null and null respectively. If one of [ifPresent] or [ifNull] is omitted, that is taken to mean that [level] should be [DiagnosticLevel.hidden] when [value] is non-null or null respectively.

This kind of diagnostics property is typically used for opaque values, like closures, where presenting the actual object is of dubious value but where reporting the presence or absence of the value is much more useful.

See also:


- [FlagsSummary], which provides similar functionality but accepts multiple flags under the same name, and is preferred if there are multiple such values that can fit into a same category (such as "listeners").
- [FlagProperty], which provides similar functionality describing whether a [value] is true or false.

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

Create a diagnostics property for values that can be present (non-null) or absent (null), but for which the exact value's [Object.toString] representation is not very transparent (e.g. a callback).

At least one of [ifPresent] or [ifNull] must be non-null.

### has

```dart
ObjectFlagProperty.has(String? name, T? value, {DiagnosticLevel level})
```

Shorthand constructor to describe whether the property has a value.

Only use if prefixing the property name with the word 'has' is a good flag name.

## 实例属性

### ifPresent
Description to use if the property [value] is not null.

If the property [value] is not null and [ifPresent] is null, the [level] for the property is [DiagnosticLevel.hidden] and the description from superclass is used.

