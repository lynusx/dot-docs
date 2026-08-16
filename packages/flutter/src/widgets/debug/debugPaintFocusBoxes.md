---
title: debugPaintFocusBoxes
slug: debugPaintFocusBoxes-variable
---

使每个 [Focus] 组件都在其边界周围绘制一个方框。

不同颜色表示不同的焦点状态：

- 绿色：该节点拥有主焦点。
- 蓝色：该节点处于焦点链中，但不拥有主焦点（即它是主焦点的祖先）。
- 青色：该节点可获得焦点，并参与焦点遍历。
- 黄色：该节点跳过焦点遍历（[FocusNode.skipTraversal] 为 true），但仍可直接获得焦点。
- 红色：该节点无法获得焦点（[FocusNode.canRequestFocus] 为 false）。

启用此选项会使每个 [Focus] 组件用一个组件包裹其子组件，如果子组件是未设置 key 的有状态组件，这可能导致状态丢失。

此设置在 release 构建中不生效。

另请参阅：

- [FocusNode]，管理某个组件子树的焦点。
- [debugFocusChanges]，在焦点发生变化时将信息记录到控制台。
