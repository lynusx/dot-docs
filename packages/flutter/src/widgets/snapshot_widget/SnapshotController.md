---
title: SnapshotController
slug: SnapshotController-class
---

A controller for the [SnapshotWidget] that controls when the child image is displayed and when to regenerated the child image.

When the value of [allowSnapshotting] is true, the [SnapshotWidget] will paint the child widgets based on the [SnapshotMode] of the snapshot widget.

The controller notifies its listeners when the value of [allowSnapshotting] changes or when [clear] is called.

To force [SnapshotWidget] to recreate the child image, call [clear].

## 构造函数

### new

```dart
SnapshotController({bool allowSnapshotting = false})
```

Create a new [SnapshotController].

By default, [allowSnapshotting] is `false` and cannot be `null`.

## 实例属性

### allowSnapshotting
no setter
Whether a snapshot of this child widget is painted in its place.

## 实例方法

### clear

```dart
void clear()
```

Reset the snapshot held by any listening [SnapshotWidget].

This has no effect if [allowSnapshotting] is `false`.

