---
title: MessageProperty
slug: MessageProperty-class
---

Debugging message displayed like a property.

{@tool snippet}

The following two properties are better expressed using this [MessageProperty] class, rather than [StringProperty], as the intent is to show a message with property style display rather than to describe the value of an actual property of the object:

```dart
MessageProperty table = MessageProperty('table size', '$columns\u00D7$rows');
MessageProperty usefulness = MessageProperty('usefulness ratio', 'no metrics collected yet (never painted)');
```
{@end-tool}
{@tool snippet}

On the other hand, [StringProperty] is better suited when the property has a concrete value that is a string:

```dart
StringProperty name = StringProperty('name', _name);
```
{@end-tool}

See also:

- [DiagnosticsNode.message], which serves the same role for messages without a clear property name.
- [StringProperty], which is a better fit for properties with string values.

## 构造函数

### new

```dart
MessageProperty(
  String name,
  String message, {
  DiagnosticsTreeStyle? style = DiagnosticsTreeStyle.singleLine,
  DiagnosticLevel level = DiagnosticLevel.info,
})
```

Create a diagnostics property that displays a message.

Messages have no concrete [value] (so [value] will return null). The message is stored as the description.

