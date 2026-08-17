---
title: BoxHitTestResult
slug: BoxHitTestResult-class
---

对 [RenderBox] 执行命中测试的结果。

此类的实例被提供给 [RenderBox.hitTest]，用于记录命中测试的结果。

## 构造函数

### new

```dart
BoxHitTestResult()
```

创建一个空的命中测试结果，用于对 [RenderBox] 进行命中测试。

### wrap

```dart
BoxHitTestResult.wrap(HitTestResult result)
```

包装 `result`，创建一个实现了 [BoxHitTestResult] 协议的 [HitTestResult]，用于对 [RenderBox]es 进行命中测试。

此方法由在 [RenderBox] 世界与非 [RenderBox] 世界之间进行适配的 [RenderObject] 使用，用于将（某个子类型的）[HitTestResult] 转换为 [BoxHitTestResult]，以便对 [RenderBox]es 进行命中测试。

添加到返回的 [BoxHitTestResult] 中的 [HitTestEntry] 实例也会被添加到被包装的 `result` 中（两者共享同一套底层数据结构来存储 [HitTestEntry] 实例）。

另请参阅：

- [HitTestResult.wrap]，将 [BoxHitTestResult] 转回通用的 [HitTestResult]。
- [SliverHitTestResult.wrap]，将 [BoxHitTestResult] 转换为 [SliverHitTestResult]，以便对 [RenderSliver] 子级进行命中测试。

## 实例方法

### addWithOutOfBandPosition

```dart
bool addWithOutOfBandPosition({
  Offset? paintOffset,
  Matrix4? paintTransform,
  Matrix4? rawTransform,
  required BoxHitTestWithOutOfBandPosition hitTest,
})
```

在手动管理位置变换逻辑的同时添加命中测试的透传方法。

子级的实际命中测试需要在提供的 `hitTest` 回调中实现。位置需要由调用方处理。

该函数返回 `hitTest` 回调的返回值。

调用此方法时应传入 `paintOffset`、`paintTransform` 或 `rawTransform` 之一，以更新命中测试栈。

- `paintOffset` 具有与传给 [addWithPaintOffset] 的 `offset` 相同的语义。

- `paintTransform` 具有与传给 [addWithPaintTransform] 的 `transform` 相同的语义，只是它必须是可逆的；确保这一点是调用方的责任。

- `rawTransform` 具有与传给 [addWithRawTransform] 的 `transform` 相同的语义。

这三者中必须恰好有一个非空。

另请参阅：

- [addWithPaintTransform]，接受一个通用的绘制变换矩阵，并更详细地记录了此 API 的预期用法。

### addWithPaintOffset

```dart
bool addWithPaintOffset({
  required Offset? offset,
  required Offset position,
  required BoxHitTest hitTest,
})
```

用于对通过 [Offset] 平移的子级进行命中测试的便捷方法。

子级的实际命中测试需要在提供的 `hitTest` 回调中实现，该回调会以变换后的 `position` 作为参数被调用。

如果父级以某个 `offset` 绘制子级，可以将此方法作为 [addWithPaintTransform] 的便捷替代。

`offset` 为 null 时会被当作提供了 [Offset.zero]。

该函数返回 `hitTest` 回调的返回值。

另请参阅：

- [addWithPaintTransform]，接受一个通用的绘制变换矩阵，并更详细地记录了此 API 的预期用法。

### addWithPaintTransform

```dart
bool addWithPaintTransform({
  required Matrix4? transform,
  required Offset position,
  required BoxHitTest hitTest,
})
```

将 `position` 变换到子级的本地坐标系，以便对该子级进行命中测试。

子级的实际命中测试需要在提供的 `hitTest` 回调中实现，该回调会以变换后的 `position` 作为参数被调用。

提供的绘制 `transform`（描述从子级到父级的 3D 变换）会先经由 [PointerEvent.removePerspectiveTransform] 移除透视分量，再取逆，然后才用于将 `position` 从父级的坐标系变换到子级的坐标系。

如果 `transform` 为 null，则会被当作单位变换处理，`position` 会原样传给 `hitTest` 回调。如果 `transform` 无法求逆，则不会调用 `hitTest` 回调，并返回 false。否则，将返回 `hitTest` 回调的返回值。

`position` 参数可以为 null，此时会原样转发给 `hitTest` 回调。当子级使用与父级不同的命中测试协议、且该协议中的实际命中测试并不需要位置信息时，将位置设为 null 会很有用。

该函数返回 `hitTest` 回调的返回值。

{@tool snippet}
当子级与父级不共享同一原点时，此方法用于 [RenderBox.hitTestChildren] 中。

```dart
abstract class RenderFoo extends RenderBox {
  final Matrix4 _effectiveTransform = Matrix4.rotationZ(50);

  @override
  void applyPaintTransform(RenderBox child, Matrix4 transform) {
    transform.multiply(_effectiveTransform);
  }

  @override
  bool hitTestChildren(BoxHitTestResult result, { required Offset position }) {
    return result.addWithPaintTransform(
      transform: _effectiveTransform,
      position: position,
      hitTest: (BoxHitTestResult result, Offset position) {
        return super.hitTestChildren(result, position: position);
      },
    );
  }
}
```

{@end-tool}

另请参阅：

- [addWithPaintOffset]，可用于仅通过 [Offset] 做简单矩阵平移的 `transform`。
- [addWithRawTransform]，接受一个直接用于变换位置、不做任何预处理的变换矩阵。

### addWithRawTransform

```dart
bool addWithRawTransform({
  required Matrix4? transform,
  required Offset position,
  required BoxHitTest hitTest,
})
```

将 `position` 变换到子级的本地坐标系，以便对该子级进行命中测试。

子级的实际命中测试需要在提供的 `hitTest` 回调中实现，该回调会以变换后的 `position` 作为参数被调用。

与 [addWithPaintTransform] 不同，提供的 `transform` 矩阵会被直接用于变换 `position`，不做任何预处理。

如果 `transform` 为 null，则会被当作单位变换处理，`position` 会原样传给 `hitTest` 回调。

该函数返回 `hitTest` 回调的返回值。

另请参阅：

- [addWithPaintTransform]，完成相同的功能，但接受的是**绘制**变换矩阵。
</content>
