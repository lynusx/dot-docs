---
title: OverlayChildLocation
slug: OverlayChildLocation-enum
---

[OverlayPortal] 用来渲染其 overlay 子级所依附的 [Overlay] 的位置。

该枚举通常在 [OverlayPortal] 中使用。

## 枚举值

### nearestOverlay

[OverlayPortal] 将其 overlay 子级渲染在组件树上方最近的祖先 [Overlay] 上。

### rootOverlay

[OverlayPortal] 将其 overlay 子级渲染在组件树上方的根 [Overlay] 上。

对于多视图（multi-view）应用而言，根 [Overlay] 指的是位于 View 下方的第一个 Overlay。
