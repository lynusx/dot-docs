---
title: DiagnosticsProperty
slug: DiagnosticsProperty-class
---

Property with a [value] of type [T].

If the default `value.toString()` does not provide an adequate description of the value, specify `description` defining a custom description.

The [showSeparator] property indicates whether a separator should be placed between the property [name] and its [value].

## 构造函数

### new

```dart
DiagnosticsProperty(
  String? name,
  T? value, {
  String? description,
  String? ifNull,
  String? ifEmpty,
  bool showName,
  bool showSeparator,
  Object? defaultValue = kNoDefaultValue,
  String? tooltip,
  bool missingIfNull = false,
  String? linePrefix,
  bool expandableValue = false,
  bool allowWrap = true,
  bool allowNameWrap = true,
  DiagnosticsTreeStyle? style = DiagnosticsTreeStyle.singleLine,
  DiagnosticLevel level = DiagnosticLevel.info,
})
```

Create a diagnostics property.

The [level] argument is just a suggestion and can be overridden if something else about the property causes it to have a lower or higher level. For example, if the property value is null and [missingIfNull] is true, [level] is raised to [DiagnosticLevel.warning].

### lazy

```dart
DiagnosticsProperty.lazy(
  String? name,
  ComputePropertyValueCallback<T> computeValue, {
  String? description,
  String? ifNull,
  String? ifEmpty,
  bool showName,
  bool showSeparator,
  Object? defaultValue = kNoDefaultValue,
  String? tooltip,
  bool missingIfNull = false,
  bool expandableValue = false,
  bool allowWrap = true,
  bool allowNameWrap = true,
  DiagnosticsTreeStyle? style = DiagnosticsTreeStyle.singleLine,
  DiagnosticLevel level = DiagnosticLevel.info,
})
```

Property with a [value] that is computed only when needed.

Use if computing the property [value] may throw an exception or is expensive.

The [level] argument is just a suggestion and can be overridden if something else about the property causes it to have a lower or higher level. For example, if calling `computeValue` throws an exception, [level] will always return [DiagnosticLevel.error].

## 实例属性

### defaultValue
The default value of this property, when it has not been set to a specific value.

For most [DiagnosticsProperty] classes, if the [value] of the property equals [defaultValue], then the priority [level] of the property is downgraded to [DiagnosticLevel.fine] on the basis that the property value is uninteresting. This is implemented by [isInteresting].

The [defaultValue] is [kNoDefaultValue] by default. Otherwise it must be of type `T?`.

### exception
no setter
Exception thrown if accessing the property [value] threw an exception.

Returns null if computing the property value did not throw an exception.

### expandableValue
Whether to expose properties and children of the value as properties and children.

### ifEmpty
Description if the property description would otherwise be empty.

### ifNull
Description if the property [value] is null.

### isInteresting
no setter
Whether to consider the property's value interesting. When a property is uninteresting, its [level] is downgraded to [DiagnosticLevel.fine] regardless of the value provided as the constructor's `level` argument.

### level
override
no setter
Priority level of the diagnostic used to control which diagnostics should be shown and filtered.

The property level defaults to the value specified by the [level] constructor argument. The level is raised to [DiagnosticLevel.error] if an [exception] was thrown getting the property [value]. The level is raised to [DiagnosticLevel.warning] if the property [value] is null and the property is not allowed to be null due to [missingIfNull]. The priority level is lowered to [DiagnosticLevel.fine] if the property [value] equals [defaultValue].

### missingIfNull
Whether a [value] of null causes the property to have [level] [DiagnosticLevel.warning] warning that the property is missing a [value].

### propertyType
no setter
The type of the property [value].

This is determined from the type argument `T` used to instantiate the [DiagnosticsProperty] class. This means that the type is available even if [value] is null, but it also means that the [propertyType] is only as accurate as the type provided when invoking the constructor.

Generally, this is only useful for diagnostic tools that should display null values in a manner consistent with the property type. For example, a tool might display a null [Color] value as an empty rectangle instead of the word "null".

### tooltip
Optional tooltip typically describing the property.

Example tooltip: 'physical pixels per logical pixel'

If present, the tooltip is added in parenthesis after the raw value when generating the string description.

### value
override
no setter
Returns the value of the property either from cache or by invoking a [ComputePropertyValueCallback].

If an exception is thrown invoking the [ComputePropertyValueCallback], [value] returns null and the exception thrown can be found via the [exception] property.

See also:

- [valueToString], which converts the property value to a string.

## 实例方法

### valueToString

```dart
String valueToString({TextTreeConfiguration? parentConfiguration})
```

Returns a string representation of the property value.

Subclasses should override this method instead of [toDescription] to customize how property values are converted to strings.

Overriding this method ensures that behavior controlling how property values are decorated to generate a nice [toDescription] are consistent across all implementations. Debugging tools may also choose to use [valueToString] directly instead of [toDescription].

`parentConfiguration` specifies how the parent is rendered as text art. For example, if the parent places all properties on one line, the value of the property should be displayed without line breaks if possible.

