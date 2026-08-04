---
title: RestorableEnumN
slug: RestorableEnumN-class
---

A [RestorableProperty] that knows how to store and restore a nullable [Enum] type.

{@macro flutter.widgets.RestorableNum}

The values are serialized using the name of the enum, obtained using the [EnumName.name] extension accessor.

The represented value is accessible via the [value] getter. The set of values in the enum are accessible via the [values] getter. Since [RestorableEnumN] allows null, this set will include null.

See also:

- [RestorableEnum], a class similar to this one that knows how to store and restore non-nullable [Enum] types.

## 构造函数

### new

```dart
RestorableEnumN(T? defaultValue, {required Iterable<T> values})
```

Creates a [RestorableEnumN].

{@macro flutter.widgets.RestorableNum.constructor}

## 实例属性

### values
The set of non-null values that this [RestorableEnumN] may represent.

This is a required field that supplies the enum values that are serialized and restored.

If a value is encountered that is not null or a value in this set, [fromPrimitives] will assert when restoring.

It is typically set to the `values` list of the enum type.

In addition to this set, because [RestorableEnumN] allows nullable values, null is also a valid value, even though it doesn't appear in this set.

{@tool snippet} For example, to create a [RestorableEnumN] with an [AxisDirection] enum value, with a default value of null, you would build it like the code below:

```dart
RestorableEnumN<AxisDirection> axis = RestorableEnumN<AxisDirection>(null, values: AxisDirection.values);
```
{@end-tool}

