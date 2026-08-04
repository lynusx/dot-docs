---
title: TextTreeRenderer
slug: TextTreeRenderer-class
---

Renderer that creates ASCII art representations of trees of [DiagnosticsNode] objects.

See also:

- [DiagnosticsNode.toStringDeep], which uses a [TextTreeRenderer] to return a string representation of this node and its descendants.

## 构造函数

### new

```dart
TextTreeRenderer({
  DiagnosticLevel minLevel = DiagnosticLevel.debug,
  int wrapWidth = 100,
  int wrapWidthProperties = 65,
  int maxDescendentsTruncatableNode = -1,
})
```

Creates a [TextTreeRenderer] object with the given arguments specifying how the tree is rendered.

Lines are wrapped to at the maximum of [wrapWidth] and the current indent plus [wrapWidthProperties] characters. This ensures that wrapping does not become too excessive when displaying very deep trees and that wrapping only occurs at the overall [wrapWidth] when the tree is not very indented. If [maxDescendentsTruncatableNode] is specified, [DiagnosticsNode] objects with `allowTruncate` set to `true` are truncated after including [maxDescendentsTruncatableNode] descendants of the node to be truncated.

## 实例方法

### render

```dart
String render(
  DiagnosticsNode node, {
  String prefixLineOne = '',
  String? prefixOtherLines,
  TextTreeConfiguration? parentConfiguration,
})
```

Renders a [node] to a String.

