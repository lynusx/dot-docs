---
title: SnapshotMode
slug: SnapshotMode-enum
---

控制 [SnapshotWidget] 如何绘制其子组件。

## 枚举值

### permissive

子组件会被生成快照，但仅当其所有后代都可以生成快照时才会这样做。

如果快照组件的子组件中存在平台视图（platform view），则不会使用快照，而是改用 [SnapshotPainter.paint] 来渲染子组件。这种方式使用的是未生成快照的子组件，并且默认不会对其做任何额外修改。

### normal

如果子组件无法生成快照，则会抛出错误。

该设置是 [SnapshotWidget] 的默认状态。

### forced

子组件会被生成快照，任何子平台视图都会被忽略。

如果存在一个不需要包含在快照中的平台视图后代，此模式会很有用。
