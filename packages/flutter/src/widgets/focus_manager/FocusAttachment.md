---
title: FocusAttachment
slug: FocusAttachment-class
---

[FocusNode] 的一个附加点。

除非要从零开始构建类似 [Focus] 或 [FocusScope] 这样的组件，否则很少需要用到 [FocusAttachment]。

[FocusNode] 一旦创建，就必须通过一个 [FocusAttachment] 对象，由其*宿主*[StatefulWidget] 附加到组件树上。[FocusAttachment] 由承载 [FocusNode] 或 [FocusScopeNode] 的 [StatefulWidget] 所拥有。每个 [FocusNode] 可以有多个 [FocusAttachment]，但该节点在任意时刻只会附加到其中一个上。

此附加点是通过调用 [FocusNode.attach] 创建的，通常在宿主组件的 [State.initState] 方法中进行。如果组件被更新为使用不同的焦点节点，那么需要在对之前的 [FocusAttachment] 调用 [detach] 之后，在 [State.didUpdateWidget] 中附加新的节点。一旦被分离，该附加点就会失效，不会再通过 [reparent] 对 [FocusNode] 做出任何改动。

如果没有这些附加点，焦点节点在构建阶段就有可能同时附加到组件树的多个部分。

## 构造函数

### _

```dart
FocusAttachment._(FocusNode _node)
```

一个私有构造函数，因为 [FocusAttachment] 只应由 [FocusNode.attach] 创建。

## 实例属性

### isAttached

无设置方法
如果关联的节点已附加到此附加点，则返回 true。

节点有可能已附加到组件树上，但尚未被放入焦点树中（即在焦点树中还没有父节点）。

## 实例方法

### detach

```dart
void detach()
```

把此附加点所关联的 [FocusNode] 从焦点树中分离，并断开它与此附加点的连接。

调用 [FocusNode.dispose] 也会自动分离该节点。

### reparent

```dart
void reparent({FocusNode? parent})
```

确保附加在此附加点的 [FocusNode] 拥有正确的父节点，必要时会进行更改。

如果给定了 [parent]，会确保给定的 [parent] 节点是附加在此附加点的节点的父节点，必要时会进行更改。不过通常不需要显式提供父节点，因为 [reparent] 会使用 [Focus.of]，为 [FocusNode.attach] 中给定的 context 确定正确的父节点。

如果 [isAttached] 为 false，调用此方法不会有任何效果。

每当关联的组件被重建时，都应调用此方法，以维护焦点层级结构。

承载某个 [FocusNode] 的 [StatefulWidget]，应在其 [State.build] 或 [State.didChangeDependencies] 方法中对其承载的节点调用此方法，以应对该组件从组件树的一个位置移动到具有不同 [FocusScope] 或 context 的另一个位置的情况。

在不使用 [Focus] 和 [FocusScope] 组件构建焦点树时，或者需要显式提供父节点时（这两种情况都不常见），必须提供可选参数 [parent]。
