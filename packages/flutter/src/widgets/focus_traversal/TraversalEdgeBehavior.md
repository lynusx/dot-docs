---
title: TraversalEdgeBehavior
slug: TraversalEdgeBehavior-enum
---

控制 [FocusScopeNode] 边缘处的焦点转移。对于移动式转移（上一个或下一个），边缘表示第一个或最后一个条目。对于方向性转移，边缘表示 [FocusScopeNode] 中最外侧的条目，例如：向下移动时，边缘节点是底部坐标最大的那个；向左移动时，边缘节点是 x 坐标最小的那个。

该枚举只控制由 [FocusTraversalPolicy] 执行的遍历行为。其他焦点转移方式，例如直接调用 [FocusNode.requestFocus] 和 [FocusNode.unfocus]，不受该枚举影响。

另请参阅：

- [FocusTraversalPolicy]：实现了该枚举背后逻辑的类。
- [FocusScopeNode]：由该枚举配置的对象。

## 枚举值

### closedLoop

使焦点保持在该焦点 scope 的条目之间。

随着边缘节点继续移动，将焦点转移到 [FocusScopeNode] 反方向的边缘节点，从而形成一个由可聚焦条目构成的闭环。

对于移动式转移，在最后一个可聚焦条目之后请求下一个焦点，会将焦点转移到第一个条目；在第一个条目之前请求焦点，则会将焦点转移到最后一个条目。

对于方向性转移，在最右侧节点继续请求向右的焦点，会将焦点转移到最左侧节点；在最左侧节点继续请求向左的焦点，会将焦点转移到最右侧节点。

### leaveFlutterView

允许焦点离开 [FlutterView]。

在最后一个可聚焦条目之后请求下一个焦点，或在第一个条目之前请求上一个焦点，会使所有已聚焦的节点失焦。如果该焦点遍历操作是由嵌入方（例如 Flutter 引擎）发起的，嵌入方会收到一个结果，表明焦点已不再位于当前 [FlutterView] 内。例如，通过键盘（通常是 TAB 键）调用的 [NextFocusAction] 会收到 [KeyEventResult.skipRemainingHandlers]，从而让嵌入方处理该快捷键。在 Web 上，控制权通常会转移给浏览器，使用户能够到达地址栏、跳出某个 `iframe`，或将焦点转移到非 Flutter 管理的 HTML 元素上。

### parentScope

允许焦点向上遍历到父级 scope。

到达当前 scope 的边缘时，请求下一个焦点会向上查找当前 scope 的父级 scope，并将焦点转移到该父级 scope 中紧邻当前 scope 的焦点节点。

如果当前 scope 之上没有父级 scope，则回退到 [closedLoop] 的行为。

### stop

在焦点 scope 的边缘处停止焦点遍历。

到达焦点 scope 的边缘时，使焦点保持在当前位置。
