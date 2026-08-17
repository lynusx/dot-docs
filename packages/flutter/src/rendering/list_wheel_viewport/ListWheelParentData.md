---
title: ListWheelParentData
slug: ListWheelParentData-class
---

供 [RenderListWheelViewport] 使用的 [ParentData]。

## 实例属性

### index

此子组件在其父组件子组件列表中的索引。

必须由 [ListWheelChildManager] 维护此值。

### transform

绘制此子组件时所应用的变换。

可用于查找此子组件在视口中的局部边界，例如在命中测试中使用。

如果子组件已被布局但未被父组件绘制，此值可能为 null；但正常情况下不应发生这种情况，因为 [RenderListWheelViewport] 会绘制它已布局的所有子组件。
