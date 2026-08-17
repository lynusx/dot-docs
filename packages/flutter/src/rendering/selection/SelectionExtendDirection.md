---
title: SelectionExtendDirection
slug: SelectionExtendDirection-enum
---

扩展选区的方向。

[DirectionallyExtendSelectionEvent] 使用此枚举描述 [Selectable] 应如何扩展其选区。

## 枚举值

### previousLine

将选区的一个边缘垂直移动到相邻的上一行。

对于文本选择，应同时考虑软换行和硬换行。

关于如何计算水平偏移量，参见 [DirectionallyExtendSelectionEvent.dx]。

### nextLine

将选区的一个边缘垂直移动到相邻的下一行。

对于文本选择，应同时考虑软换行和硬换行。

关于如何计算水平偏移量，参见 [DirectionallyExtendSelectionEvent.dx]。

### forward

将选区边缘在同一行内向前移动到某个水平偏移量处。

如果没有正在进行的选区，选区必须从第一行（或非文本 selectable 中等价于第一行的位置）开始，并在同一行内向该水平偏移量方向选择。

接收到带此枚举值的 [DirectionallyExtendSelectionEvent] 的 selectable 必须返回 [SelectionResult.end]。

关于如何计算水平偏移量，参见 [DirectionallyExtendSelectionEvent.dx]。

### backward

将选区边缘在同一行内向后移动到某个水平偏移量处。

如果没有正在进行的选区，选区必须从最后一行（或非文本 selectable 中等价于最后一行的位置）开始，并在同一行内向该水平偏移量方向反向选择。

接收到带此枚举值的 [DirectionallyExtendSelectionEvent] 的 selectable 必须返回 [SelectionResult.end]。

关于如何计算水平偏移量，参见 [DirectionallyExtendSelectionEvent.dx]。
