---
title: debugPaintSizeEnabled
slug: debugPaintSizeEnabled-variable
---

使每个 RenderBox 在其边界处绘制一个方框，并为一些额外的对象（例如 [RenderPadding]）绘制构造线。

方框的边缘会以 1 像素宽的 `const Color(0xFF00FFFF)` 轮廓线绘制。

间距会以纯色的 `const Color(0x90909090)` 区域绘制。

内边距会使用 [debugPaintPadding]，以纯色 `const Color(0x900090FF)` 填充，其内侧边缘以 `const Color(0xFF0090FF)` 描边。
