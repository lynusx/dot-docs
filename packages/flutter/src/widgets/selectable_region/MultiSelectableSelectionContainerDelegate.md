---
title: MultiSelectableSelectionContainerDelegate
slug: MultiSelectableSelectionContainerDelegate-class
---

一个委托，负责处理多个 [Selectable] 子项的事件和更新。

通过跟踪哪些 [Selectable] 位于选区边缘，来优化更新性能。子类应实现 [ensureChildUpdated]，描述 [Selectable] 被加入选区时应如何表现。

## 构造函数

### new

```dart
MultiSelectableSelectionContainerDelegate()
```

创建一个 [MultiSelectableSelectionContainerDelegate] 实例。

## 实例属性

### compareOrder

无 setter
此委托用于确定可选项选择顺序的比较函数。

默认为屏幕顺序。

### contentLength

override
无 setter
此 [SelectionContainerDelegate] 下内容的总长度。

该值由此委托所管理的每个 [Selectable] 的 [Selectable.contentLength] 推导而来。

### currentSelectionEndIndex

当前包含选区结束边缘的 [Selectable]。

### currentSelectionStartIndex

当前包含选区起始边缘的 [Selectable]。

### selectables

获取此委托正在管理的 [Selectable] 列表。

## 实例方法

### didChangeSelectables

```dart
void didChangeSelectables()
```

当此委托完成对 [Selectable] 的更新时调用。

### dispatchSelectionEventToChild

```dart
SelectionResult dispatchSelectionEventToChild(
  Selectable selectable,
  SelectionEvent event,
)
```

将选择事件分发给特定的 [Selectable]。

如果子类需要在发送 [SelectionEvent] 之前生成额外的事件或处理，可重写此方法。

### ensureChildUpdated

```dart
void ensureChildUpdated(Selectable selectable)
```

确保 [Selectable] 子项已收到最新的选择事件。

当有新的 [Selectable] 加入委托，且其屏幕位置落入先前的选区内时，会调用此方法。

子类负责更新这个新加入的 [Selectable] 的选区状态。

### getSelectedContent

```dart
SelectedContent? getSelectedContent()
```

override
复制所有 [Selectable] 已选中的内容。

### getSelection

```dart
SelectedContentRange? getSelection()
```

override
综合此委托下管理的每个 [Selectable] 子项的 [SelectedContentRange]，返回一个 [SelectedContentRange]。

当没有任何内容被选中，或任一选区边缘尚未设置时，此方法将返回 `null`。

### getSelectionGeometry

```dart
SelectionGeometry getSelectionGeometry()
```

获取子 [Selectable] 的合并 [SelectionGeometry]。

### handleClearSelection

```dart
SelectionResult handleClearSelection(ClearSelectionEvent event)
```

移除此委托所管理的所有 [Selectable] 的选区。

### handleDirectionallyExtendSelection

```dart
SelectionResult handleDirectionallyExtendSelection(
  DirectionallyExtendSelectionEvent event,
)
```

按指定的 [TextGranularity] 扩展当前选区。

### handleGranularlyExtendSelection

```dart
SelectionResult handleGranularlyExtendSelection(
  GranularlyExtendSelectionEvent event,
)
```

按指定的 [TextGranularity] 扩展当前选区。

### handleSelectAll

```dart
SelectionResult handleSelectAll(SelectAllSelectionEvent event)
```

选中所有 [Selectable] 的全部内容。

### handleSelectParagraph

```dart
SelectionResult handleSelectParagraph(
  SelectParagraphSelectionEvent event,
)
```

在位置 [SelectParagraphSelectionEvent.globalPosition] 处的 [Selectable] 中选中一个段落。

### handleSelectWord

```dart
SelectionResult handleSelectWord(SelectWordSelectionEvent event)
```

在位置 [SelectWordSelectionEvent.globalPosition] 处的 [Selectable] 中选中一个单词。

### handleSelectionEdgeUpdate

```dart
SelectionResult handleSelectionEdgeUpdate(
  SelectionEdgeUpdateEvent event,
)
```

更新选区边缘。

### layoutDidChange

```dart
void layoutDidChange()
```

通知此委托容器的布局已发生变化。
