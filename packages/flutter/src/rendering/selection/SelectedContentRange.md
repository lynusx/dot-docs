---
title: SelectedContentRange
slug: SelectedContentRange-class
---

此类存储 [Selectable] 或 [SelectionHandler] 下选区的范围信息。

对于给定的 [Selectable] 或 [SelectionHandler]，可通过调用 [SelectionHandler.getSelection] 获取其 [SelectedContentRange]。

## 构造函数

### new

```dart
const SelectedContentRange({
  required int startOffset,
  required int endOffset,
})
```

使用给定的值创建一个 [SelectedContentRange]。

## 实例属性

### endOffset

选区结束位置相对于内容起始处的偏移量。

{@macro flutter.rendering.selection.SelectedContentRange.selectionOffsets}

### startOffset

选区起始位置相对于内容起始处的偏移量。

{@template flutter.rendering.selection.SelectedContentRange.selectionOffsets}
例如，[Text] 组件的内容采用 [TextSpan] 树的格式。

以下面的 [Text] 组件和 [TextSpan] 树为例：

{@tool snippet}

```dart
const Text.rich(
  TextSpan(
    text: 'Hello world, ',
    children: <InlineSpan>[
      WidgetSpan(
        child: Text('how are you today? '),
      ),
      TextSpan(
        text: 'Good, thanks for asking.',
      ),
    ],
  ),
)
```

{@end-tool}

如果从 'world' 的开头选到 [TextSpan] 树末尾 '.' 的结尾，[SelectionHandler.getSelection] 返回的 [SelectedContentRange] 将相对于该 [TextSpan] 树的文本计算，其中 [WidgetSpan] 的内容会被展平处理。此时 [startOffset] 为 6，[endOffset] 为 56。这里考虑了 [WidgetSpan] 中内容的长度（即 19），因此内容总长度为 56。
{@endtemplate}
