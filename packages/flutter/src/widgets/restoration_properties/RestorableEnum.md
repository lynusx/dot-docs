---
title: RestorableEnum
slug: RestorableEnum-class
---

A [RestorableProperty] that knows how to store and restore an [Enum] type.

{@macro flutter.widgets.RestorableNum}

The values are serialized using the name of the enum, obtained using the [EnumName.name] extension accessor.

The represented value is accessible via the [value] getter.

See also:

- [RestorableEnumN], a class similar to this one that knows how to store and restore nullable [Enum] types.

## 构造函数

### new

```dart
RestorableEnum(T defaultValue, {required Iterable<T> values})
```

Creates a [RestorableEnum].

{@macro flutter.widgets.RestorableNum.constructor}

## 实例属性

### values
The set of values that this [RestorableEnum] may represent.

This is a required field that supplies the possible enum values that can be serialized and restored.

If a value is encountered that is not in this set, [fromPrimitives] will assert when restoring.

It is typically set to the `values` list of the enum type.

{@tool snippet} For example, to create a [RestorableEnum] with an [AxisDirection] enum value, with a default value of [AxisDirection.up], you would build it like the code below:

```dart
RestorableEnum<AxisDirection> axis = RestorableEnum<AxisDirection>(AxisDirection.up, values: AxisDirection.values);
```
{@end-tool}

