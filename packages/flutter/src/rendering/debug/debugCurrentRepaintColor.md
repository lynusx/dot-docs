---
title: debugCurrentRepaintColor
slug: debugCurrentRepaintColor-variable
---

重新绘制图层时用来叠加的当前颜色。

实现 [debugRepaintRainbowEnabled] 或 [debugRepaintTextRainbowEnabled] 的绘制调试代码会使用此变量。

如果这两个标志中任意一个被启用，[RenderView.compositeFrame] 就会递增此值。
