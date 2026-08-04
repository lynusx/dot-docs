---
title: DiagnosticsSerializationDelegate
slug: DiagnosticsSerializationDelegate-class
---

A delegate that configures how a hierarchy of [DiagnosticsNode]s should be serialized.

Implement this class in a subclass to fully configure how [DiagnosticsNode]s get serialized.

## 构造函数

### new

```dart
const DiagnosticsSerializationDelegate({
  int subtreeDepth,
  bool includeProperties,
})
```

Creates a simple [DiagnosticsSerializationDelegate] that controls the [subtreeDepth] and whether to [includeProperties].

For additional configuration options, extend [DiagnosticsSerializationDelegate] and provide custom implementations for the methods of this class.

## 实例属性

### expandPropertyValues
no setter
Whether properties that have a [Diagnosticable] as value should be expanded.

### includeProperties
no setter
Whether to include the properties of a [DiagnosticsNode] in the serialization.

Defaults to false.

See also:

- [filterProperties], which provides a way to filter the properties that will be included.

### subtreeDepth
no setter
Controls how many levels of children will be included in the serialized hierarchy of [DiagnosticsNode]s.

Defaults to zero.

See also:

- [filterChildren], which provides a way to filter the children that will be included.

## 实例方法

### additionalNodeProperties

```dart
Map<String, Object?> additionalNodeProperties(
  DiagnosticsNode node, {
  bool fullDetails = true,
})
```

Returns a serializable map of additional information that will be included in the serialization of the given [DiagnosticsNode].

This method is called for every [DiagnosticsNode] that's included in the serialization.

### copyWith

```dart
DiagnosticsSerializationDelegate copyWith({
  int subtreeDepth,
  bool includeProperties,
})
```

Creates a copy of this [DiagnosticsSerializationDelegate] with the provided values.

### delegateForNode

```dart
DiagnosticsSerializationDelegate delegateForNode(
  DiagnosticsNode node,
)
```

Returns the [DiagnosticsSerializationDelegate] to be used for adding the provided [DiagnosticsNode] to the serialization.

By default, this will return a copy of this delegate, which has the [subtreeDepth] reduced by one.

This is called for nodes that will be added to the serialization as property or child of another node. It may return the same delegate if no changes to it are necessary.

### filterChildren

```dart
List<DiagnosticsNode> filterChildren(
  List<DiagnosticsNode> nodes,
  DiagnosticsNode owner,
)
```

Filters the list of [DiagnosticsNode]s that will be included as children for the given `owner` node.

The callback may return a subset of the children in the provided list or replace the entire list with new child nodes.

See also:

- [subtreeDepth], which controls how many levels of children will be included in the serialization.

### filterProperties

```dart
List<DiagnosticsNode> filterProperties(
  List<DiagnosticsNode> nodes,
  DiagnosticsNode owner,
)
```

Filters the list of [DiagnosticsNode]s that will be included as properties for the given `owner` node.

The callback may return a subset of the properties in the provided list or replace the entire list with new property nodes.

By default, `nodes` is returned as-is.

See also:

- [includeProperties], which controls whether properties will be included at all.

### truncateNodesList

```dart
List<DiagnosticsNode> truncateNodesList(
  List<DiagnosticsNode> nodes,
  DiagnosticsNode? owner,
)
```

Truncates the given list of [DiagnosticsNode] that will be added to the serialization as children or properties of the `owner` node.

The method must return a subset of the provided nodes and may not replace any nodes. While [filterProperties] and [filterChildren] completely hide a node from the serialization, truncating a node will leave a hint in the serialization that there were additional nodes in the result that are not included in the current serialization.

By default, `nodes` is returned as-is.

