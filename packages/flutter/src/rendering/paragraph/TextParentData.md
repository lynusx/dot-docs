---
title: TextParentData
slug: TextParentData-class
---

由 [RenderParagraph] 和 [RenderEditable] 使用，用于标注内联内容（例如 [WidgetSpan]）的父数据。

## 实例属性

### offset

no setter
在父级坐标系中绘制该子级所使用的偏移量。

值为 `null` 表示该内联组件未被布局。例如，该内联组件从未被布局过，或该内联组件因省略而被移除时。

### span

与此渲染子级关联的 [PlaceholderSpan]。

此字段通常由 [ParentDataWidget] 设置，在调用 `performLayout` 时通常不为 null。
