---
title: SelectionEvent
slug: SelectionEvent-class
---

选择事件的抽象基类。

不应直接使用此类。要处理某个选择事件，应将其向下转型为特定子类。可以使用 [type] 来查找应转型到哪个子类。

另请参阅：

- [SelectAllSelectionEvent]，用于选中所有内容的事件。
- [ClearSelectionEvent]，用于清除选区的事件。
- [SelectWordSelectionEvent]，用于选中指定位置单词的事件。
- [SelectionEdgeUpdateEvent]，用于更新选区边缘的事件。
- [SelectionEventType]，用于确定子类类型。

## 实例属性

### type

此选择事件的类型。
