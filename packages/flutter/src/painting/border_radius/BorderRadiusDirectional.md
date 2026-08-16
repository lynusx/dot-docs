---
title: BorderRadiusDirectional
slug: BorderRadiusDirectional-class
---

一组不可变的矩形四角半径值，但四个角是按书写方向来指定的。

可用它来为一个盒子的前缘或后缘指定圆角半径，这样当文本对齐方向翻转时（例如英文文本中位于右上角，但在阿拉伯文文本中位于左上角），圆角也会翻转到另一侧。

另请参阅：

- [BorderRadius]，它是使用物理方位标签（`topLeft` 和 `topRight`，而非 `topStart` 和 `topEnd`）的变体。

## 构造函数

### all

```dart
const BorderRadiusDirectional.all(Radius radius)
```

创建一个圆角半径对象，其所有角的半径均为 [radius]。

### circular

```dart
BorderRadiusDirectional.circular(double radius)
```

创建一个圆角半径对象，其所有角的半径均为 [Radius.circular(radius)]。

为获得更好的性能，请考虑改用 `const` 修饰的 [BorderRadiusDirectional.all] 构造函数。

### horizontal

```dart
const BorderRadiusDirectional.horizontal({
  Radius start = Radius.zero,
  Radius end = Radius.zero,
})
```

创建一个水平对称的圆角半径对象，其中矩形起始边和结束边的两个角具有相同的半径。

### only

```dart
const BorderRadiusDirectional.only({
  Radius topStart = Radius.zero,
  Radius topEnd = Radius.zero,
  Radius bottomStart = Radius.zero,
  Radius bottomEnd = Radius.zero,
})
```

创建一个圆角半径对象，仅给定的非零值生效，其余角均为直角。

### vertical

```dart
const BorderRadiusDirectional.vertical({
  Radius top = Radius.zero,
  Radius bottom = Radius.zero,
})
```

创建一个垂直对称的圆角半径对象，其中矩形顶边和底边的两个角具有相同的半径。

## 静态属性

### zero

一个所有角半径均为零的圆角半径对象。

请考虑改用 [BorderRadius.zero]，因为该对象效果相同，但 [resolve] 的开销更低。

## 静态方法

### lerp

```dart
BorderRadiusDirectional? lerp(
  BorderRadiusDirectional? a,
  BorderRadiusDirectional? b,
  double t,
)
```

在两个 [BorderRadiusDirectional] 对象之间进行线性插值。

若任一参数为 null，此函数将从 [BorderRadiusDirectional.zero] 开始插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### bottomEnd

下结束角的 [Radius]。

### bottomStart

下起始角的 [Radius]。

### topEnd

上结束角的 [Radius]。

### topStart

上起始角的 [Radius]。

## 操作符

### %

```dart
BorderRadiusDirectional operator %(double other)
```

override
按给定因子计算每个角的余数。

### *

```dart
BorderRadiusDirectional operator *(double other)
```

override
按给定因子缩放 [BorderRadiusDirectional] 的每个角。

### +

```dart
BorderRadiusDirectional operator +(BorderRadiusDirectional other)
```

返回两个 [BorderRadiusDirectional] 对象之和。

### -

```dart
BorderRadiusDirectional operator -(BorderRadiusDirectional other)
```

返回两个 [BorderRadiusDirectional] 对象之差。

### -

```dart
BorderRadiusDirectional operator -()
```

override
返回一个各角均取负值的 [BorderRadiusDirectional] 对象。

这等同于将该对象乘以 -1.0。

### /

```dart
BorderRadiusDirectional operator /(double other)
```

override
按给定因子除以 [BorderRadiusDirectional] 的每个角。

### ~/

```dart
BorderRadiusDirectional operator ~/(double other)
```

override
按给定因子对 [BorderRadiusDirectional] 的每个角进行整除。
