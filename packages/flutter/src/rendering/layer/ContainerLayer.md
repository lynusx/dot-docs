---
title: ContainerLayer
slug: ContainerLayer-class
---

一个组合图层（composited layer），持有一个子节点列表。

[ContainerLayer] 实例只是简单地接收一个子节点列表，并按顺序将它们插入组合渲染结果中。[ContainerLayer] 有一些子类会在此过程中应用更复杂的效果。

## 实例属性

### firstChild

no setter
此图层子节点列表中的第一个组合图层。

### hasChildren

no setter
返回此图层是否至少有一个子图层。

### lastChild

no setter
此图层子节点列表中的最后一个组合图层。

## 实例方法

### addChildrenToScene

```dart
void addChildrenToScene(ui.SceneBuilder builder)
```

将此图层的所有子节点上传到引擎。

此方法通常由 [addToScene] 用于将子节点插入场景。[ContainerLayer] 的子类通常会重写 [addToScene]，先使用 [ui.SceneBuilder] API 为场景应用效果，然后通过 [addChildrenToScene] 插入其子节点，最后在 [addToScene] 返回前撤销前述效果。

### append

```dart
void append(Layer child)
```

将给定图层添加到此图层子节点列表的末尾。

### applyTransform

```dart
void applyTransform(Layer? child, Matrix4 transform)
```

将合成给定子节点时会应用的变换，应用到给定的矩阵上。

具体来说，此方法应该应用作用于子节点 _原点（origin）_ 的变换。在对一串图层链使用 [applyTransform] 时，除非该链中最深的图层在 [addToScene] 中把 `layerOffset` 归零（即向其子节点传递 [Offset.zero]，并将传入的任何 `layerOffset` 以变换等形式固化进 [ui.SceneBuilder]，而该变换也会包含在 [applyTransform] 所应用的变换中），否则结果是不可靠的。

举例来说，如果 [addToScene] 应用了 `layerOffset`，然后向子节点传递 [Offset.zero]，那么此处应用的变换中就应该包含它；反之，如果 [addToScene] 只是将 `layerOffset` 传给子节点，那么此处应用的变换中就不应包含它。

此方法只有在刚调用完 [addToScene]、且任何属性尚未被修改的情况下才有效。

默认实现不执行任何操作，因为默认情况下，[ContainerLayer] 会在 [ContainerLayer] 自身的原点处合成其子节点。

`child` 参数通常不应为空，因为原则上一个图层可以对每个子节点分别进行变换。不过某些图层可能明确允许其值为空，例如它们知道会对所有子节点应用相同的变换。

此方法由 [FollowerLayer] 使用，用于将其子节点变换到 [LeaderLayer] 的位置。

### buildScene

```dart
ui.Scene buildScene(ui.SceneBuilder builder)
```

将此图层视为根节点，在引擎中构建一个场景（一棵图层树）。

### depthFirstIterateChildren

```dart
List<Layer> depthFirstIterateChildren()
```

按深度优先顺序返回此图层的后代节点。

### redepthChild

```dart
void redepthChild(Layer child)
```

调整给定 [child] 的 [depth]，使其大于此节点自身的 [depth]。

只应在 [redepthChildren] 的重写方法中调用此方法。

### removeAllChildren

```dart
void removeAllChildren()
```

从此图层的子节点列表中移除所有子节点。
