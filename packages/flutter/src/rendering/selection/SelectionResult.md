---
title: SelectionResult
slug: SelectionResult-enum
---

处理 [SelectionEvent] 之后的结果。

[SelectionEvent] 由 [SelectionRegistrar] 发送，交由 [SelectionHandler.dispatchSelectionEvent] 处理。[SelectionHandler] 或 [Selectable] 的子类在处理事件后必须返回合适的 [SelectionResult]。

[SelectionContainer] 使用此结果来确定选区如何在其 [Selectable] 子组件之间扩展。

## 枚举值

### next

在此 [Selectable] 中已没有可继续向前选择的内容，进一步的选择应扩展到屏幕顺序中的下一个 [Selectable]。

{@template flutter.rendering.selection.SelectionResult.footNote}
此值用于 [SelectionHandler] 或 [Selectable] 的子类处理完 [SelectionEdgeUpdateEvent] 之后。
{@endtemplate}

### previous

选区未到达此 [Selectable]，且在屏幕顺序中位于其之前。

{@macro flutter.rendering.selection.SelectionResult.footNote}

### end

选区在此 [Selectable] 中结束。

此 [Selectable] 的部分内容可能被选中，也可能没有，但仍有内容可继续向前或向后选择。

{@macro flutter.rendering.selection.SelectionResult.footNote}

### pending

在当前帧中无法确定结果。

这通常用于子树正在滚动以显示更多内容的情况。

{@macro flutter.rendering.selection.SelectionResult.footNote}

### none

此选择事件没有对应的结果。

用于选区结果不适用的情况，例如 [SelectAllSelectionEvent]、[ClearSelectionEvent] 和 [SelectWordSelectionEvent]。
