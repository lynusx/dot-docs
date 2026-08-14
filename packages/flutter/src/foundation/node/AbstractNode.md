---
title: AbstractNode
slug: AbstractNode-class
---

已废弃；框架内部已不再使用，将在 Flutter 未来版本中移除。

如需相关功能，请直接在子类中内联实现所需的逻辑。

树中的一个抽象节点。

AbstractNode 具有深度、附着状态和父节点的概念，但没有子节点模型。

当子类需要更改某个子节点的父节点时，应视情况调用 `parent.adoptChild(child)` 或 `parent.dropChild(child)`。子类可以根据需要暴露用于操作树结构的 API（例如为 `child` 属性提供 setter，或提供 `add()` 方法来操作列表）。

当前的父节点通过 [parent] 属性暴露。

当前的附着状态通过 [attached] 暴露。任何被视为已附着的树，其根节点都应通过调用 [attach] 手动附着。除此之外，不应直接调用 [attach] 和 [detach] 方法；附着状态由前面提到的 [adoptChild] 和 [dropChild] 方法自动管理。

具有子节点的子类必须按照这些方法文档中的说明重写 [attach] 和 [detach]。

节点的 [depth] 始终大于其祖先节点。同级节点之间的深度没有任何保证。节点的深度用于确保节点按深度顺序处理。子节点的 [depth] 可以比父节点的 [depth] 大不止 1，因为 [depth] 值永远不会减小：唯一重要的是它必须大于父节点。设想一棵树，根节点为 A，子节点为 B，孙节点为 C。最初，A 的 [depth] 为 0，B 为 1，C 为 2。如果将 C 移动为 A 的子节点（即 B 的同级节点），这些数值不会改变，C 的 [depth] 仍然是 2。[depth] 由 [adoptChild] 和 [dropChild] 方法自动维护。

## 实例属性

### attached

no setter
此节点是否处于一棵根节点已附着到某处的树中。

在调用 [attach] 期间，该值变为 `true`。

在调用 [detach] 期间，该值变为 `false`。

### depth

no setter
此节点在树中的深度。

树中节点的深度会随着向下遍历单调递增。

### owner

no setter
此节点的所有者（若未附着则为 `null`）。

此节点所属的整棵子树将拥有相同的所有者。

### parent

no setter
此节点在树中的父节点。

## 实例方法

### adoptChild

```dart
void adoptChild(covariant AbstractNode child)
```

将给定节点标记为此节点的子节点。

子类在获得一个新的子节点时应调用此函数。

### attach

```dart
void attach(covariant Object owner)
```

将此节点标记为已附着到给定的所有者。

通常只应由 [parent] 的 [attach] 方法调用，或由 [owner] 用于将树的根节点标记为已附着。

具有子节点的子类应重写此方法，在调用继承的方法（即 `super.attach(owner)`）之后，将其所有子节点 [attach] 到相同的 [owner]。

### detach

```dart
void detach()
```

将此节点标记为已分离。

通常只应由 [parent] 的 [detach] 调用，或由 [owner] 用于将树的根节点标记为已分离。

具有子节点的子类应重写此方法，在调用继承的方法（即 `super.detach()`）之后，将其所有子节点 [detach]。

### dropChild

```dart
void dropChild(covariant AbstractNode child)
```

断开给定节点与此节点的连接。

子类在失去一个子节点时应调用此函数。

### redepthChild

```dart
void redepthChild(AbstractNode child)
```

调整给定 [child] 的 [depth]，使其大于此节点自身的 [depth]。

只应在 [redepthChildren] 的重写方法中调用此方法。

### redepthChildren

```dart
void redepthChildren()
```

调整此节点子节点（如果有）的 [depth]。

在具有子节点的子类中重写此方法，为每个子节点调用 [redepthChild]。不要直接调用此方法。
