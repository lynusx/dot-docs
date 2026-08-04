---
title: SelectedContentRange
slug: SelectedContentRange-class
---

This class stores the range information of the selection under a [Selectable] or [SelectionHandler].

The [SelectedContentRange] for a given [Selectable] or [SelectionHandler] can be retrieved by calling [SelectionHandler.getSelection].

## 构造函数

### new

```dart
const SelectedContentRange({
  required int startOffset,
  required int endOffset,
})
```

Creates a [SelectedContentRange] with the given values.

## 实例属性

### endOffset
The end of the selection relative to the start of the content.

{@macro flutter.rendering.selection.SelectedContentRange.selectionOffsets}

### startOffset
The start of the selection relative to the start of the content.

{@template flutter.rendering.selection.SelectedContentRange.selectionOffsets}
For example a [Text] widget's content is in the format of an [TextSpan] tree.

Take the [Text] widget and [TextSpan] tree below:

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

If we select from the beginning of 'world' to the end of the '.' at the end of the [TextSpan] tree, the [SelectedContentRange] from [SelectionHandler.getSelection] will be relative to the text of the [TextSpan] tree, with [WidgetSpan] content being flattened. The [startOffset] will be 6, and [endOffset] will be 56. This takes into account the length of the content in the [WidgetSpan], which is 19, making the overall length of the content 56.
{@endtemplate}

