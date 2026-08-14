---
title: TextTreeRenderer
slug: TextTreeRenderer-class
---

用于为 [DiagnosticsNode] 对象树生成 ASCII 艺术表示的渲染器。

另请参阅：

- [DiagnosticsNode.toStringDeep]，使用 [TextTreeRenderer] 返回该节点及其所有后代节点的字符串表示形式。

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

使用给定参数创建一个 [TextTreeRenderer] 对象，指定树的渲染方式。

行会在 [wrapWidth] 与当前缩进加 [wrapWidthProperties] 字符数二者的较大值处换行。这样可以确保在显示非常深的树时不会出现过度换行，而当树的缩进不深时，换行只会发生在整体的 [wrapWidth] 处。如果指定了 [maxDescendentsTruncatableNode]，则 `allowTruncate` 设为 `true` 的 [DiagnosticsNode] 对象在包含 [maxDescendentsTruncatableNode] 个待截断节点的后代之后会被截断。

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

将 [node] 渲染为一个字符串。
