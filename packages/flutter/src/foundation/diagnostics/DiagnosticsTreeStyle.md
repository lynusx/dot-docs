---
title: DiagnosticsTreeStyle
slug: DiagnosticsTreeStyle-enum
---

用于在 [DiagnosticsNode] 树中显示节点的样式。

在发布模式下，这些样式可能会被忽略，因为此时诊断信息会被压缩或截断以节省二进制文件大小。

另请参阅：

- [DiagnosticsNode.toStringDeep]，为这些样式生成文本艺术树。

## 枚举值

### none

不显示树的样式，用于发布模式。

### sparse

用于显示树的稀疏样式。

另请参阅：

- [RenderObject]，使用此样式。

### offstage

用虚线将节点与其父节点相连。

另请参阅：

- [RenderSliverMultiBoxAdaptor]，使用此样式来区分离屏子节点与在屏子节点。

### dense

比 [sparse] 样式略紧凑的版本。

另请参阅：

- [Element]，使用此样式。

### transition

支持从一种样式的节点过渡到另一种样式的子节点的样式。

另请参阅：

- [RenderParagraph]，使用此样式以与 [RenderObject] 树的 [DiagnosticsTreeStyle.sparse] 样式兼容的方式显示 [TextSpan] 子项。

### error

用于显示描述错误内容的样式。

另请参阅：

- [FlutterError]，在描述错误的树中，对根节点使用此样式。

### whitespace

仅使用空白字符渲染树，而不使用线条连接父子节点。

另请参阅：

- [SliverGeometry]，使用此样式。

### flat

渲染树时完全不对子节点进行缩进。

另请参阅：

- [DiagnosticsStackTrace]，使用此样式。

### singleLine

在单行内渲染树，不显示子节点。

### errorProperty

使用适用于错误消息中属性的样式渲染树。

名称单独占一行，值和属性显示在下一行。

另请参阅：

- [singleLine]，显示相同的信息，但将属性和值保持在同一行。

### shallow

只渲染节点的直接属性，而非完整的树。

另请参阅：

- [DebugOverflowIndicatorMixin]，使用此样式仅显示节点的直接子节点。

### truncateChildren

只渲染节点的子节点，在树变得过大之前进行截断。
