---
title: SelectableRegionSelectionStatus
slug: SelectableRegionSelectionStatus-enum
---

[SelectableRegion] 下选区的状态。

可以通过 [SelectableRegionSelectionStatusScope.maybeOf] 获取某个 [SelectableRegion] 的这个值。

在选择手势（如点击和轻触以选择）以及键盘快捷键操作期间，[SelectableRegion] 下的这个值会被频繁更新。

## 枚举值

### changing

表示 [SelectableRegion] 下的选区正在变化中。

当用户通过选择手势和键盘快捷键更新 [SelectableRegion] 的选区时，该选区就处于变化中状态。例如，在通过点击并拖动进行文本选择的过程中，[SelectableRegion] 的选区会被视为正在变化，直到用户释放点击后，才会被视为已完成。

### finalized

表示 [SelectableRegion] 下的选区已完成。

当用户不再通过选择手势或键盘快捷键更新 [SelectableRegion] 的选区时，该选区就处于已完成状态。例如，在鼠标拖动结束、触摸长按拖动结束、单击以折叠选区、双击/双击轻触以选中单词、ctrl + A / cmd + A 全选，或三击/三次轻触以选中段落时，选区都会变为已完成状态。
