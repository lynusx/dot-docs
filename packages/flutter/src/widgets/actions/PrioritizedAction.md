---
title: PrioritizedAction
slug: PrioritizedAction-class
---

一个遍历 [Intent] 列表、并调用其中第一个已启用意图的 [Action]。

必须先调用 [isEnabled] 方法，再调用 [invoke]。调用 [isEnabled] 会通过查找第一个动作已启用的意图来配置该对象。如果这些动作有机会改变其启用状态，那么在调用 [invoke] 之前必须再次调用 [isEnabled]。
