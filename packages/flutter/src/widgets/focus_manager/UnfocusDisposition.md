---
title: UnfocusDisposition
slug: UnfocusDisposition-enum
---

描述调用 [FocusNode.unfocus] 之后应该发生什么。

另请参阅：

- [FocusNode.unfocus]：以此枚举作为其 `disposition` 参数。

## 枚举值

### scope

使此节点最近的、可获得焦点的包裹作用域获得焦点，但不会像 [previouslyFocusedChild] 那样向下查找叶子级的 [FocusScopeNode.focusedChild]。

以这种方式聚焦作用域，会在该包裹作用域获得焦点时清空其 [FocusScopeNode.focusedChild] 历史记录。因此，在取消焦点之后调用像 [FocusNode.nextFocus] 这样的遍历方法，会使 [FocusTraversalPolicy] 选择它认为应排在该作用域中第一位的节点。

这是 [FocusNode.unfocus] 的默认取值。

### previouslyFocusedChild

使此节点最近的、可获得焦点的包裹作用域中先前获得焦点的子节点获得焦点。

如果不存在先前获得焦点的子节点，则等同于使用 [scope] 取值。

以此取值取消焦点，会使 [FocusNode.unfocus] 沿树向上走到最近的、可获得焦点的包裹作用域，然后开始沿树向下走，在其 [FocusScopeNode.focusedChild] 处查找已获焦的子节点。

如果 [FocusScopeNode.focusedChild] 是一个作用域，则继续查找它的 [FocusScopeNode.focusedChild]，以此类推，直到找到非作用域的叶子级 [FocusScopeNode.focusedChild]；如果找不到，则找到一个没有已获焦子节点的叶子作用域。
