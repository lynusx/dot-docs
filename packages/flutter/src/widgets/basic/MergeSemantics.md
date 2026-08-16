---
title: MergeSemantics
slug: MergeSemantics-class
---

一个合并其后代语义的组件。

它会使以该节点为根的子树中的所有语义，在语义树中合并为一个节点。例如，如果你有一个组件，其中一个 Text 节点紧挨着一个复选框组件，就可以用这个组件把 Text 节点的标签与复选框"已勾选"的语义状态合并成一个同时包含标签和勾选状态的节点。否则，该标签会作为与复选框分离的独立功能呈现，用户就无法确定它们是相关联的。

{@tool snippet}

以下代码片段展示了如何使用 [MergeSemantics] 来合并 [Checkbox] 和 [Text] 组件的语义。

```dart
MergeSemantics(
  child: Row(
    children: <Widget>[
      Checkbox(
        value: true,
        onChanged: (bool? value) {},
      ),
      const Text('Settings'),
    ],
  ),
)
```

{@end-tool}

请注意，如果子树中的两个节点具有相互冲突的语义，结果可能会变得没有意义。例如，一个既有已勾选复选框、又有未勾选复选框的子树，会被呈现为已勾选状态。所有标签都会被合并成一个字符串（各标签之间用换行符分隔）。如果被合并子树中的多个节点都能处理语义手势，那么按树的顺序排在最前面的那个节点将接收回调。

## 构造函数

### new

```dart
const MergeSemantics({Key? key, Widget? child})
```

创建一个合并其后代语义的组件。
