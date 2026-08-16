---
title: FractionalOffset
slug: FractionalOffset-class
---

一个以 [Size] 的分数形式表示的偏移量。

`FractionalOffset(1.0, 0.0)` 表示 [Size] 的右上角。

`FractionalOffset(0.0, 1.0)` 表示 [Size] 的左下角。

`FractionalOffset(0.5, 2.0)` 表示一个位于 [Size] 水平方向正中、并在矩形底部之下偏移了 [Size] 高度的点。

[FractionalOffset] 类以距左上角的距离来指定偏移量，不受 [TextDirection] 影响。

## 设计说明

[FractionalOffset] 和 [Alignment] 是同一信息的两种不同表示方式：矩形内某个位置相对于矩形尺寸的表示。这两个类的区别在于它们所使用的坐标系不同。

[FractionalOffset] 使用以矩形左上角为原点的坐标系，而 [Alignment] 使用以矩形中心为原点的坐标系。

从历史上看，[FractionalOffset] 早于 [Alignment] 出现。当我们尝试让 [FractionalOffset] 支持根据 [TextDirection] 自适应时，遇到了困难：将原点放在左上角会引入一种从左到右的偏向性，这种偏向性很难消除。

通过将原点放在中心，[Alignment] 和 [AlignmentDirectional] 得以使用相同的原点，这意味着无论在 [TextDirection.rtl] 还是 [TextDirection.ltr] 下，都可以用一个线性函数将 [AlignmentDirectional] 解析为 [Alignment]。

在大多数场景下，[Alignment] 都比 [FractionalOffset] 更合适，应优先使用 [Alignment] 而非 [FractionalOffset]。我们继续保留 [FractionalOffset] 的实现，是为了支持早于 [Alignment] 出现的代码。

另请参阅：

- [Alignment]，它使用以矩形中心（而非矩形左上角）为基准的坐标系。

## 构造函数

### new

```dart
const FractionalOffset(double dx, double dy)
```

创建一个分数偏移量。

### fromOffsetAndRect

```dart
FractionalOffset.fromOffsetAndRect(Offset offset, Rect rect)
```

根据指定的偏移量和矩形创建一个分数偏移量。

假定该偏移量与矩形使用相同的原点。

如果该偏移量是相对于矩形左上角的，请改用 [FractionalOffset.fromOffsetAndSize]，并传入 `rect.size`。

返回的 [FractionalOffset] 以 [Rect] 的分数形式，描述 [Offset] 在 [Rect] 中的位置。

### fromOffsetAndSize

```dart
FractionalOffset.fromOffsetAndSize(Offset offset, Size size)
```

根据指定的偏移量和尺寸创建一个分数偏移量。

返回的 [FractionalOffset] 以 [Size] 的分数形式，描述 [Offset] 在 [Size] 中的位置。

## 静态属性

### bottomCenter

底边中点。

### bottomLeft

左下角。

### bottomRight

右下角。

### center

中心点，水平和垂直方向均居中。

### centerLeft

左边中点。

### centerRight

右边中点。

### topCenter

顶边中点。

### topLeft

左上角。

### topRight

右上角。

## 静态方法

### lerp

```dart
FractionalOffset? lerp(
  FractionalOffset? a,
  FractionalOffset? b,
  double t,
)
```

在两个 [FractionalOffset] 之间进行线性插值。

如果其中一个为 null，此函数将从 [FractionalOffset.center] 开始插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### dx

no setter
水平方向上的距离分数。

值为 0.0 对应最左侧的边缘，值为 1.0 对应最右侧的边缘。取值不限于该范围：负值表示左边缘以左的位置，大于 1.0 的值表示右边缘以右的位置。

### dy

no setter
垂直方向上的距离分数。

值为 0.0 对应最顶端的边缘，值为 1.0 对应最底端的边缘。取值不限于该范围：负值表示顶部以上的位置，大于 1.0 的值表示底部以下的位置。
</content>
