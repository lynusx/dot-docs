---
title: AlignmentDirectional
slug: AlignmentDirectional-class
---

一种以 [Size] 的比例表示的偏移量，但其水平分量取决于书写方向。

它可用于表示这样一种偏移：在 [TextDirection.ltr] 文本中是距左侧的偏移，在 [TextDirection.rtl] 文本中是距右侧的偏移，而无需关心当前的文本方向。

另请参阅：

- [Alignment]，一种以物理方式定义的对比类型（即其水平分量不依赖于文本方向）。

## 构造函数

### new

```dart
const AlignmentDirectional(double start, double y)
```

创建一个方向性对齐方式。

## 静态属性

### bottomCenter

沿底边的中心点。

可以考虑改用 [Alignment.bottomCenter]，因为它无需 [resolve] 即可使用。

### bottomEnd

"end" 一侧的底部角。

### bottomStart

"start" 一侧的底部角。

### center

水平和垂直方向都居中的中心点。

可以考虑改用 [Alignment.center]，因为它无需 [resolve] 即可使用。

### centerEnd

沿 "end" 边的中心点。

### centerStart

沿 "start" 边的中心点。

### topCenter

沿顶边的中心点。

可以考虑改用 [Alignment.topCenter]，因为它无需 [resolve] 即可使用。

### topEnd

"end" 一侧的顶部角。

### topStart

"start" 一侧的顶部角。

## 静态方法

### lerp

```dart
AlignmentDirectional? lerp(
  AlignmentDirectional? a,
  AlignmentDirectional? b,
  double t,
)
```

在两个 [AlignmentDirectional] 之间进行线性插值。

如果其中任意一个为 null，此函数会从 [AlignmentDirectional.center] 开始插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### start

水平方向上的距离比例。

值为 -1.0 对应 "start" 一侧的边缘，在 [TextDirection.ltr] 上下文中是左侧，在 [TextDirection.rtl] 上下文中是右侧。值为 1.0 对应相对的边缘，即 "end" 一侧。取值不限于该范围：小于 -1.0 的值表示超出起始边缘的位置，大于 1.0 的值表示超出结束边缘的位置。

此值会通过 [resolve] 方法归一化为 [Alignment.x] 值。

### y

垂直方向上的距离比例。

值为 -1.0 对应最顶部边缘，值为 1.0 对应最底部边缘。取值不限于该范围：小于 -1.0 的值表示顶部以上的位置，大于 1.0 的值表示底部以下的位置。

[resolve] 方法会将此值原样传递给 [Alignment.y]，不做修改。

## 操作符

### %

```dart
AlignmentDirectional operator %(double other)
```

override
按给定因子计算每个维度上的余数。

### *

```dart
AlignmentDirectional operator *(double other)
```

override
按给定因子缩放 [AlignmentDirectional] 的每个维度。

### +

```dart
AlignmentDirectional operator +(AlignmentDirectional other)
```

返回两个 [AlignmentDirectional] 的和。

### -

```dart
AlignmentDirectional operator -(AlignmentDirectional other)
```

返回两个 [AlignmentDirectional] 的差。

### -

```dart
AlignmentDirectional operator -()
```

override
返回给定 [AlignmentDirectional] 的负值。

### /

```dart
AlignmentDirectional operator /(double other)
```

override
按给定因子对 [AlignmentDirectional] 的每个维度做除法。

### ~/

```dart
AlignmentDirectional operator ~/(double other)
```

override
按给定因子对 [AlignmentDirectional] 的每个维度做整除。
