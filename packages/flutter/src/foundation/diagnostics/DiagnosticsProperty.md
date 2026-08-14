---
title: DiagnosticsProperty
slug: DiagnosticsProperty-class
---

此属性的 [value] 类型为 [T]。

如果默认的 `value.toString()` 无法充分描述该值，可以指定 `description` 来定义自定义描述。

[showSeparator] 属性表示是否应在属性 [name] 与其 [value] 之间放置分隔符。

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

创建一个诊断属性。

[level] 参数只是一个建议值，如果属性的其他方面导致其级别应更低或更高，可以被覆盖。例如，如果属性值为 null 且 [missingIfNull] 为 true，则 [level] 会被提升为 [DiagnosticLevel.warning]。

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

此属性的 [value] 仅在需要时才会计算。

如果计算属性 [value] 可能抛出异常或开销较大，可使用此构造函数。

[level] 参数只是一个建议值，如果属性的其他方面导致其级别应更低或更高，可以被覆盖。例如，如果调用 `computeValue` 抛出异常，[level] 将始终返回 [DiagnosticLevel.error]。

## 实例属性

### defaultValue

此属性未被设置为特定值时的默认值。

对于大多数 [DiagnosticsProperty] 子类，如果属性的 [value] 等于 [defaultValue]，则该属性的优先级 [level] 会被降级为 [DiagnosticLevel.fine]，因为此时属性值被视为不重要。这一逻辑由 [isInteresting] 实现。

[defaultValue] 默认值为 [kNoDefaultValue]，否则其类型必须为 `T?`。

### exception

no setter
访问属性 [value] 时抛出的异常。

如果计算属性值未抛出异常，则返回 null。

### expandableValue

是否将该值的属性和子项作为此属性的属性和子项公开。

### ifEmpty

若属性描述原本会为空时使用的描述。

### ifNull

属性 [value] 为 null 时使用的描述。

### isInteresting

no setter
是否将该属性的值视为重要。当属性不重要时，无论构造函数的 `level` 参数提供了什么值，其 [level] 都会被降级为 [DiagnosticLevel.fine]。

### level

override
no setter
诊断信息的优先级，用于控制哪些诊断信息应被显示和过滤。

属性级别默认为 [level] 构造函数参数指定的值。如果获取属性 [value] 时抛出了 [exception]，则级别会被提升为 [DiagnosticLevel.error]；如果属性 [value] 为 null，且因 [missingIfNull] 而不允许为 null，则级别会被提升为 [DiagnosticLevel.warning]；如果属性 [value] 等于 [defaultValue]，则优先级会被降低为 [DiagnosticLevel.fine]。

### missingIfNull

[value] 为 null 时，是否使该属性的 [level] 变为 [DiagnosticLevel.warning]，以警示该属性缺少 [value]。

### propertyType

no setter
属性 [value] 的类型。

该类型由实例化 [DiagnosticsProperty] 类时使用的类型参数 `T` 决定。这意味着即使 [value] 为 null，该类型信息依然可用；但也意味着 [propertyType] 的准确性取决于调用构造函数时提供的类型。

一般来说，这只对需要以与属性类型一致的方式显示 null 值的诊断工具有用。例如，某个工具可能会将 null 的 [Color] 值显示为一个空矩形，而不是"null"这个词。

### tooltip

通常用于描述该属性的可选工具提示。

工具提示示例："physical pixels per logical pixel"（每逻辑像素对应的物理像素数）。

如果存在该工具提示，生成字符串描述时会将其以括号形式添加在原始值之后。

### value

override
no setter
返回该属性的值，可能来自缓存，也可能通过调用 [ComputePropertyValueCallback] 获取。

如果调用 [ComputePropertyValueCallback] 时抛出异常，[value] 将返回 null，抛出的异常可通过 [exception] 属性查看。

另请参阅：

- [valueToString]，用于将属性值转换为字符串。

## 实例方法

### valueToString

```dart
String valueToString({TextTreeConfiguration? parentConfiguration})
```

返回该属性值的字符串表示形式。

子类应重写此方法而非 [toDescription]，以自定义属性值转换为字符串的方式。

重写此方法可确保控制属性值如何被装饰以生成美观的 [toDescription] 的行为在所有实现中保持一致。调试工具也可以选择直接使用 [valueToString] 而非 [toDescription]。

`parentConfiguration` 指定父节点以文本艺术形式渲染的方式。例如，如果父节点将所有属性放在一行中显示，则该属性的值也应尽可能不带换行地显示。
