---
title: kMiniButtonOffsetAdjustment
slug: kMiniButtonOffsetAdjustment-variable
---

如果 [FloatingActionButton] 在 [Scaffold] 中被用于特定位置，它会向屏幕边缘靠近移动 [kMiniButtonOffsetAdjustment] 像素。

此设计旨在配合将 [FloatingActionButton.mini] 设为 true 使用，以便让浮动操作按钮看起来与 [Scaffold.body] 中 [ListView] 里 [ListTile] 的 [ListTile.leading] 插槽中的 [CircleAvatar] 对齐。

具体来说：

- 在以下位置中，[FloatingActionButton] 会在*水平*方向上更靠近屏幕边缘：
- [FloatingActionButtonLocation.miniStartTop]
- [FloatingActionButtonLocation.miniStartFloat]
- [FloatingActionButtonLocation.miniStartDocked]
- [FloatingActionButtonLocation.miniEndTop]
- [FloatingActionButtonLocation.miniEndFloat]
- [FloatingActionButtonLocation.miniEndDocked]
- 在以下位置中，[FloatingActionButton] 会在*垂直*方向上更靠近屏幕底部：
- [FloatingActionButtonLocation.miniStartFloat]
- [FloatingActionButtonLocation.miniCenterFloat]
- [FloatingActionButtonLocation.miniEndFloat]
