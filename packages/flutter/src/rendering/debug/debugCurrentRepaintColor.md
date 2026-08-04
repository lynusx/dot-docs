---
title: debugCurrentRepaintColor
slug: debugCurrentRepaintColor-variable
---

The current color to overlay when repainting a layer.

This is used by painting debug code that implements [debugRepaintRainbowEnabled] or [debugRepaintTextRainbowEnabled].

The value is incremented by [RenderView.compositeFrame] if either of those flags is enabled.

