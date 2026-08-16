---
title: BorderRadius
slug: BorderRadius-class
---

矩形每个角的一组不可变半径。

当形状为 [BoxShape.rectangle] 时，由 [BoxDecoration] 使用。

[BorderRadius] 类以视觉角（如 [topLeft]）来指定偏移量。这些值不受 [TextDirection] 影响。要同时支持从左到右和从右到左的布局，可以考虑使用 [BorderRadiusDirectional]，它以相对于 [TextDirection]（通常从环境中的 [Directionality] 获取）的方式表示。

## 构造函数

### all

```dart
const BorderRadius.all(Radius radius)
```

创建一个所有半径都为 [radius] 的边框圆角。

### circular

```dart
BorderRadius.circular(double radius)
```

创建一个所有半径都为 [Radius.circular(radius)] 的边框圆角。

可以考虑改用 `const` 的 [BorderRadius.all] 构造函数以获得更好的性能。

### horizontal

```dart
const BorderRadius.horizontal({
  Radius left = Radius.zero,
  Radius right = Radius.zero,
})
```

创建一个水平对称的边框圆角，矩形左右两侧的半径相同。

### only

```dart
const BorderRadius.only({
  Radius topLeft = Radius.zero,
  Radius topRight = Radius.zero,
  Radius bottomLeft = Radius.zero,
  Radius bottomRight = Radius.zero,
})
```

创建一个只有给定非零值的边框圆角。其余角为直角。

### vertical

```dart
const BorderRadius.vertical({
  Radius top = Radius.zero,
  Radius bottom = Radius.zero,
})
```

创建一个垂直对称的边框圆角，矩形上下两侧的半径相同。

## 静态属性

### zero

所有半径均为零的边框圆角。

## 静态方法

### lerp

```dart
BorderRadius? lerp(BorderRadius? a, BorderRadius? b, double t)
```

在两个 [BorderRadius] 对象之间进行线性插值。

如果其中任意一个为 null，此函数会从 [BorderRadius.zero] 开始插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### bottomLeft

左下角的 [Radius]。

### bottomRight

右下角的 [Radius]。

### topLeft

左上角的 [Radius]。

### topRight

右上角的 [Radius]。

## 实例方法

### copyWith

```dart
BorderRadius copyWith({
  Radius? topLeft,
  Radius? topRight,
  Radius? bottomLeft,
  Radius? bottomRight,
})
```

返回此 BorderRadius 的一个副本，其中给定字段被替换为新值。

### toRRect

```dart
RRect toRRect(Rect rect)
```

根据当前边框圆角和一个 [Rect] 创建一个 [RRect]。

如果任意半径在 x 或 y 方向上为负值，这些值会被限制为零，以生成有效的 [RRect]。

### toRSuperellipse

```dart
RSuperellipse toRSuperellipse(Rect rect)
```

根据当前边框圆角和一个 [Rect] 创建一个 [RSuperellipse]。

如果任意半径在 x 或 y 方向上为负值，这些值会被限制为零，以生成有效的 [RRect]。

## 操作符

### %

```dart
BorderRadius operator %(double other)
```

override
按给定因子计算每个角的余数。

### *

```dart
BorderRadius operator *(double other)
```

override
按给定因子缩放 [BorderRadius] 的每个角。

### +

```dart
BorderRadius operator +(BorderRadius other)
```

返回两个 [BorderRadius] 对象的和。

### -

```dart
BorderRadius operator -(BorderRadius other)
```

返回两个 [BorderRadius] 对象的差。

### -

```dart
BorderRadius operator -()
```

override
返回每个角都取负后的 [BorderRadius] 对象。

这等同于将该对象乘以 -1.0。

### /

```dart
BorderRadius operator /(double other)
```

override
按给定因子对 [BorderRadius] 的每个角做除法。

### ~/

```dart
BorderRadius operator ~/(double other)
```

override
按给定因子对 [BorderRadius] 的每个角做整除。
