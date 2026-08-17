---
title: SelectionHandler
slug: SelectionHandler-class
---

用于处理 [SelectionEvent] 的抽象接口。

此接口由 [Selectable] 和 [SelectionContainerDelegate] 扩展，通常不直接使用。

{@template flutter.rendering.SelectionHandler}
此类将 [SelectionGeometry] 作为其 [value] 返回，并负责在接收到选择事件导致其选区几何信息发生变化时通知其监听器。
{@endtemplate}

## 实例属性

### contentLength

无设置器
此对象中内容的长度。

## 实例方法

### dispatchSelectionEvent

```dart
SelectionResult dispatchSelectionEvent(SelectionEvent event)
```

处理发送给此对象的 [SelectionEvent]。

子类需要更新自身的选区，或将 [SelectionEvent] 委托给其子树处理。

这里的 `event` 是 [SelectionEvent] 的子类。检查 [SelectionEvent.type] 以确定分发给此处理器的是哪种事件，并相应地处理。

另请参阅：

- [SelectionEventType]，其中包含所有可能的类型。

### getSelectedContent

```dart
SelectedContent? getSelectedContent()
```

获取此对象中已选中的内容。

如果没有任何内容被选中，则返回 `null`。

### getSelection

```dart
SelectedContentRange? getSelection()
```

获取表示此对象中已选范围的 [SelectedContentRange]。

如果没有任何内容被选中，子类应返回 `null`。

### pushHandleLayers

```dart
void pushHandleLayers(LayerLink? startHandle, LayerLink? endHandle)
```

将此处理器标记为负责推送选择控点的 [LeaderLayer]。

如果给定的层链接（layer link）不为 null，此处理器负责用它们推送对应的 leader layer。如果此处理器只负责推送一个层链接，则可能只有一个层为非 null。

`startHandle` 需要放置在选区起始位置的视觉位置上，`endHandle` 需要放置在选区结束位置的视觉位置上。通常这些视觉位置应与 [SelectionGeometry.startSelectionPoint] 和 [SelectionGeometry.endSelectionPoint] 相同。
