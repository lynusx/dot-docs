---
title: SnapshotController
slug: SnapshotController-class
---

[SnapshotWidget] 的控制器，用于控制何时显示子组件的图像快照，以及何时重新生成该图像快照。

当 [allowSnapshotting] 的值为 true 时，[SnapshotWidget] 会根据该快照组件的 [SnapshotMode] 来绘制子组件。

当 [allowSnapshotting] 的值发生变化，或调用了 [clear] 时，该控制器会通知其监听器。

要强制 [SnapshotWidget] 重新创建子组件的图像快照，可以调用 [clear]。

## 构造函数

### new

```dart
SnapshotController({bool allowSnapshotting = false})
```

创建一个新的 [SnapshotController]。

默认情况下，[allowSnapshotting] 为 `false`，且不能为 `null`。

## 实例属性

### allowSnapshotting

无 setter
是否用该子组件的快照替代它本身进行绘制。

## 实例方法

### clear

```dart
void clear()
```

重置所有正在监听的 [SnapshotWidget] 所持有的快照。

如果 [allowSnapshotting] 为 `false`，此操作不会产生任何效果。
