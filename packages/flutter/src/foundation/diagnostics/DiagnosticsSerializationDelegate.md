---
title: DiagnosticsSerializationDelegate
slug: DiagnosticsSerializationDelegate-class
---

用于配置 [DiagnosticsNode] 树应如何被序列化的委托。

在子类中实现此类，可以完全自定义配置 [DiagnosticsNode] 的序列化方式。

## 构造函数

### new

```dart
const DiagnosticsSerializationDelegate({
  int subtreeDepth,
  bool includeProperties,
})
```

创建一个简单的 [DiagnosticsSerializationDelegate]，用于控制 [subtreeDepth] 以及是否 [includeProperties]。

如需更多配置选项，可继承 [DiagnosticsSerializationDelegate] 并为此类的方法提供自定义实现。

## 实例属性

### expandPropertyValues

no setter
是否展开以 [Diagnosticable] 为值的属性。

### includeProperties

no setter
序列化时是否包含 [DiagnosticsNode] 的属性。

默认值为 false。

另请参阅：

- [filterProperties]，提供了一种过滤将被包含的属性的方式。

### subtreeDepth

no setter
控制在 [DiagnosticsNode] 序列化后的层次结构中，将包含多少层子节点。

默认值为零。

另请参阅：

- [filterChildren]，提供了一种过滤将被包含的子节点的方式。

## 实例方法

### additionalNodeProperties

```dart
Map<String, Object?> additionalNodeProperties(
  DiagnosticsNode node, {
  bool fullDetails = true,
})
```

返回一个可序列化的映射，包含将被纳入给定 [DiagnosticsNode] 序列化结果中的附加信息。

该方法会针对被纳入序列化结果的每一个 [DiagnosticsNode] 调用。

### copyWith

```dart
DiagnosticsSerializationDelegate copyWith({
  int subtreeDepth,
  bool includeProperties,
})
```

使用提供的值创建此 [DiagnosticsSerializationDelegate] 的副本。

### delegateForNode

```dart
DiagnosticsSerializationDelegate delegateForNode(
  DiagnosticsNode node,
)
```

返回用于将给定 [DiagnosticsNode] 添加到序列化结果中所使用的 [DiagnosticsSerializationDelegate]。

默认情况下，此方法会返回此委托的一个副本，其 [subtreeDepth] 减一。

此方法会针对将作为另一个节点的属性或子节点被添加到序列化结果中的节点调用。如果不需要做任何改动，也可以返回同一个委托。

### filterChildren

```dart
List<DiagnosticsNode> filterChildren(
  List<DiagnosticsNode> nodes,
  DiagnosticsNode owner,
)
```

过滤将作为给定 `owner` 节点的子节点被包含的 [DiagnosticsNode] 列表。

该回调可以返回给定列表的一个子集，也可以用新的子节点替换整个列表。

另请参阅：

- [subtreeDepth]，控制序列化中将包含多少层子节点。

### filterProperties

```dart
List<DiagnosticsNode> filterProperties(
  List<DiagnosticsNode> nodes,
  DiagnosticsNode owner,
)
```

过滤将作为给定 `owner` 节点的属性被包含的 [DiagnosticsNode] 列表。

该回调可以返回给定列表的一个子集，也可以用新的属性节点替换整个列表。

默认情况下，直接原样返回 `nodes`。

另请参阅：

- [includeProperties]，控制是否包含属性。

### truncateNodesList

```dart
List<DiagnosticsNode> truncateNodesList(
  List<DiagnosticsNode> nodes,
  DiagnosticsNode? owner,
)
```

截断将作为 `owner` 节点的子节点或属性被添加到序列化结果中的给定 [DiagnosticsNode] 列表。

该方法必须返回所提供节点的一个子集，且不能替换任何节点。[filterProperties] 和 [filterChildren] 会将节点从序列化结果中完全隐藏，而截断节点则会在序列化结果中留下提示，说明结果中还存在未被包含的其他节点。

默认情况下，直接原样返回 `nodes`。
