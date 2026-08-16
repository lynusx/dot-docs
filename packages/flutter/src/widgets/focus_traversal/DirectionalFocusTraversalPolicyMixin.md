---
title: DirectionalFocusTraversalPolicyMixin
slug: DirectionalFocusTraversalPolicyMixin-mixin
---

一个 mixin 类，提供了按指定方向查找节点的实现。

它可以混入到其他只想实现新的上一个/下一个策略的 [FocusTraversalPolicy] 实现中。

由于导航顺序中出现滞后现象是不可取的，该实现会在受影响的 [FocusScopeNode] 的策略数据上维护一个已访问位置的栈。如果上一次的方向与当前方向相反，本策略会将焦点请求发送给上一次获得焦点的节点。若切换到既不是当前方向、也不是其反方向的其他方向，则会清空该栈。

例如，如果焦点先向下、向下、向下移动，然后又向上、向上、向上移动，那么在两个方向上都会经过相同的组件路径。但是，如果焦点先向下、向下、向下，然后向左、向右，接着再向上、向上、向上移动，则上行路径可能与下行路径不同，因为改变移动轴会重置历史记录。

本类实现的算法会在 [FocusScope] 内考虑一条沿移动方向延伸的条带，其宽度或高度（取决于方向）等于当前聚焦组件的宽度或高度，并在该条带内沿移动方向查找最近的组件。如果条带内未找到任何组件，则会挑选在垂直方向上边缘距离该条带最近的组件。如果两个条带外的组件与条带的距离相同，则挑选沿移动方向最近的那一个。当到达 [FocusScope] 指定方向的边缘时，会根据 [FocusScopeNode.directionalTraversalEdgeBehavior] 采取不同的行为。对于 [TraversalEdgeBehavior.closedLoop]，算法会在条带内重新选择反方向上最远的节点。对于 [TraversalEdgeBehavior.parentScope]，条带会扩展到父级 [FocusScopeNode]；如果在父级中仍然是边缘节点，则会继续按父级的 [FocusScopeNode.directionalTraversalEdgeBehavior] 继续查找；如果当前 scope 之上没有父级 scope，则回退到 [TraversalEdgeBehavior.closedLoop] 的行为。对于 [TraversalEdgeBehavior.leaveFlutterView]，焦点会丢失。对于 [TraversalEdgeBehavior.stop]，当前聚焦的元素将保持不变。

该算法的目标是挑选出（对用户而言）不会显得沿错误坐标轴遍历的组件——如果只是单纯按某一坐标轴上的距离对组件排序，就可能出现这种情况——同时又能沿某个方向跳转到下一个逻辑上合理的组件，而不会跳过其他组件。

另请参阅：

- [FocusNode]：关于焦点系统的说明。
- [FocusTraversalGroup]：将组件树层级中位于其下方的 [Focus] 节点分组，并为其施加遍历策略的组件。
- [WidgetOrderTraversalPolicy]：依据组件创建顺序来描述遍历顺序的策略。
- [ReadingOrderTraversalPolicy]：按照当前 [Directionality] 下自然的"阅读顺序"来描述遍历顺序的策略。
- [OrderedTraversalPolicy]：通过 [FocusTraversalOrder] 组件显式描述遍历顺序的策略。

## 实例方法

### inDirection

```dart
bool inDirection(
  FocusNode currentNode,
  TraversalDirection direction,
)
```

override
在包含 [currentNode] 的 [FocusScope] 中，将焦点移动到给定 [direction] 方向上的下一个组件。

该方法通过检查节点树来确定给定 [direction] 方向上下一个应接收焦点的节点，然后对其调用 [FocusNode.requestFocus]。

如果成功找到节点并请求了焦点，则返回 true。

会在受影响的 [FocusScopeNode] 的策略数据上维护一个已访问位置的栈。如果上一次的方向与当前方向相反，本策略会将焦点请求发送给上一次获得焦点的节点。若切换到既不是当前方向、也不是其反方向的其他方向，则会清空该栈。

如果子类调用该函数时返回 true，则子类也应返回 true，且不应再向任何节点请求焦点。
