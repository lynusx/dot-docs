---
title: DiagnosticPropertiesBuilder
slug: DiagnosticPropertiesBuilder-class
---

Builder to accumulate properties and configuration used to assemble a [DiagnosticsNode] from a [Diagnosticable] object.

## 构造函数

### new

```dart
DiagnosticPropertiesBuilder()
```

Creates a [DiagnosticPropertiesBuilder] with [properties] initialize to an empty array.

### fromProperties

```dart
DiagnosticPropertiesBuilder.fromProperties(List<DiagnosticsNode> properties)
```

Creates a [DiagnosticPropertiesBuilder] with a given [properties].

## 实例属性

### defaultDiagnosticsTreeStyle
Default style to use for the [DiagnosticsNode] if no style is specified.

### emptyBodyDescription
Description to show if the node has no displayed properties or children.

### properties
List of properties accumulated so far.

## 实例方法

### add

```dart
void add(DiagnosticsNode property)
```

Add a property to the list of properties.

