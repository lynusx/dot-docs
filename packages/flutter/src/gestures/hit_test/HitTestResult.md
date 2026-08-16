---
title: HitTestResult
slug: HitTestResult-class
---

执行一次命中测试所得的结果。

## 构造函数

### new

```dart
HitTestResult()
```

创建一个空的命中测试结果。

### wrap

```dart
HitTestResult.wrap(HitTestResult result)
```

包装 `result`（通常是 [HitTestResult] 的某个子类型），创建一个通用的 [HitTestResult]。

添加到返回的 [HitTestResult] 中的 [HitTestEntry] 也会被添加到被包装的 `result` 中（两者共享同一套用于存储 [HitTestEntry] 的底层数据结构）。

## 实例属性

### path

无 setter
命中测试过程中记录下的、不可修改的 [HitTestEntry] 对象列表。

path 中的第一个条目最为具体，通常是被测试树中位于叶子节点的那个。事件传播从最具体（即第一个）的条目开始，并沿 path 依次进行。

## 实例方法

### add

```dart
void add(HitTestEntry entry)
```

将一个 [HitTestEntry] 添加到 path 中。

新条目会被添加到 path 的末尾，这意味着条目应当按从最具体到最不具体的顺序添加，通常是在向上遍历被测试树的过程中完成的。

### popTransform

```dart
void popTransform()
```

移除通过 [pushTransform] 或 [pushOffset] 添加的最后一个变换。

此方法仅供子类使用，子类必须为其使用者提供针对特定坐标空间的公开包装方法（参见 [BoxHitTestResult.addWithPaintTransform] 这个示例）。

在对某个需要调用 [pushTransform] 或 [pushOffset] 的子节点完成命中测试后，必须调用此方法。

另请参阅：

- [pushTransform] 和 [pushOffset]，详细描述了这对函数的使用场景。

### pushOffset

```dart
void pushOffset(Offset offset)
```

压入一个新的平移偏移量，此后通过 [add] 添加的所有 [HitTestEntry] 都会应用该偏移量，直到通过 [popTransform] 将其移除为止。

此方法仅供子类使用，子类必须为其使用者提供针对特定坐标空间的公开包装方法（参见 [BoxHitTestResult.addWithPaintOffset] 这个示例）。

提供的 `offset` 应描述如何将 [PointerEvent] 从方法调用者的坐标空间变换到其子节点的坐标空间。通常 `offset` 是子节点相对于父节点偏移量的反值。

在对与父节点原点不同的子节点执行命中测试之前，[HitTestable] 需要通过子类中定义的便捷方法间接调用此方法。完成对该子节点的命中测试后，必须调用 [popTransform] 以移除该子节点专属的 `transform`。

另请参阅：

- [pushTransform]，与 [pushOffset] 类似，但除了平移之外还支持通用变换。
- [BoxHitTestResult.addWithPaintOffset]，此函数针对 [RenderBox] 命中测试的公开包装方法。
- [SliverHitTestResult.addWithAxisOffset]，此函数针对 [RenderSliver] 命中测试的公开包装方法。

### pushTransform

```dart
void pushTransform(Matrix4 transform)
```

压入一个新的变换矩阵，此后通过 [add] 添加的所有 [HitTestEntry] 都会应用该变换，直到通过 [popTransform] 将其移除为止。

此方法仅供子类使用，子类必须为其使用者提供针对特定坐标空间的公开包装方法（参见 [BoxHitTestResult.addWithPaintTransform] 这个示例）。

提供的 `transform` 矩阵应描述如何将 [PointerEvent] 从方法调用者的坐标空间变换到其子节点的坐标空间。在大多数情况下，`transform` 是通过对 [RenderObject.applyPaintTransform] 的求逆结果运行 [PointerEvent.removePerspectiveTransform] 以移除透视分量而得到的。

如果提供的 `transform` 是一个平移矩阵，使用带有该平移偏移量的 [pushOffset] 会快得多。

在对与父节点原点不同的子节点执行命中测试之前，[HitTestable] 需要通过子类中定义的便捷方法间接调用此方法。完成对该子节点的命中测试后，必须调用 [popTransform] 以移除该子节点专属的 `transform`。

另请参阅：

- [pushOffset]，与 [pushTransform] 类似，但仅限于平移，在这种情况下速度更快。
- [BoxHitTestResult.addWithPaintTransform]，此函数针对 [RenderBox] 命中测试的公开包装方法。
