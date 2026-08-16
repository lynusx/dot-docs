---
title: SelectableRegionState
slug: SelectableRegionState-class
---

[SelectableRegion] 的 State。

## 实例属性

### contextMenuAnchors

无 setter
{@macro flutter.widgets.EditableText.getAnchors}

另请参阅：

- [contextMenuButtonItems]，它为默认上下文菜单按钮提供 [ContextMenuButtonItem]。

### contextMenuButtonItems

无 setter
返回一组 [ContextMenuButtonItem]，代表当前平台默认选择菜单中的按钮。

另请参阅：

- [SelectableRegion.getSelectableButtonItems]，它扮演类似角色，但适用于任何可选择文本，而不仅限于 SelectableRegion。
- [EditableTextState.contextMenuButtonItems]，它扮演类似角色，但针对的是不仅可选择还可编辑的内容。
- [contextMenuAnchors]，它提供默认上下文菜单的锚点位置。
- [AdaptiveTextSelectionToolbar]，它构建工具栏本身，可通过 [AdaptiveTextSelectionToolbar.buttonItems] 接收一组 [ContextMenuButtonItem]。
- [AdaptiveTextSelectionToolbar.getAdaptiveButtons]，它根据给定的 [ContextMenuButtonItem] 为当前平台构建按钮组件。

### endGlyphHeight

无 setter
当前选区末端的行高。

### selectionEndpoints

无 setter
返回当前选区各端点的局部坐标。

### selectionOverlay

无 setter
当前屏幕上可见的 [SelectionOverlay]。

如果没有可见的 [SelectionOverlay]，则可能为 null。

### startGlyphHeight

无 setter
当前选区起始处的行高。

## 实例方法

### clearSelection

```dart
void clearSelection()
```

移除此 [SelectableRegion] 上正在进行的选区。
