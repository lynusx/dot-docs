---
title: EmptyTextSelectionControls
slug: EmptyTextSelectionControls-class
---

不显示任何工具栏或控制柄的文本选择控件。

这是一个占位实现，适合在开发过程中临时使用，但不适用于生产环境。例如，它没有为用户提供任何与选区交互的方式：桌面端没有上下文菜单，移动端没有工具栏或拖动控制柄等。在生产环境中，请考虑使用 [MaterialTextSelectionControls]，或创建 [TextSelectionControls] 的自定义子类。

全局变量 [emptyTextSelectionControls] 就是该类的一个可用实例。
