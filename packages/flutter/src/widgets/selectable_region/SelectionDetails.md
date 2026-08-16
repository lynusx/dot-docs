---
title: SelectionDetails
slug: SelectionDetails-class
---

一个只读接口，用于获取 [SelectionListener] 下选区的详细信息。

其中包括表明选区是折叠还是未折叠的状态信息，以及 [SelectedContentRange]，后者包含相对于报告此对象的 [SelectionListener] 而言，选区的起始和结束偏移量。

通常通过向 [SelectionListener] 提供一个 [SelectionListenerNotifier]，并从 [SelectionListenerNotifier.selection] 获取该值来访问此对象。

## 实例属性

### range

无 setter
所属 [SelectionListener] 子树的计算所得选区范围。

如果没有任何内容被选中，则返回 `null`。

### status

无 setter
表示是否存在选区，以及该选区是否已折叠的状态。
