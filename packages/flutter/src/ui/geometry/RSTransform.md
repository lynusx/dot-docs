---
title: RSTransform
slug: RSTransform-class
---

一个由平移、旋转和统一缩放组合而成的变换。

由 [Canvas.drawAtlas] 使用。相比完整的矩阵，这是一种表示这些简单变换更高效的方式。

## 构造函数

### new

```dart
RSTransform(double scos, double ssin, double tx, double ty)
```

创建一个 RSTransform。

[RSTransform] 表示平移、围绕特定点的旋转以及缩放系数的组合。

第一个参数 `scos` 是旋转角的余弦值乘以缩放系数。

第二个参数 `ssin` 是旋转角的正弦值乘以同一个缩放系数。

第三个参数是平移的 x 坐标，减去 `scos` 参数乘以旋转点 x 坐标的值，再加上 `ssin` 参数乘以旋转点 y 坐标的值。

第四个参数是平移的 y 坐标，减去 `ssin` 参数乘以旋转点 x 坐标的值，再减去 `scos` 参数乘以旋转点 y 坐标的值。

[RSTransform.fromComponents] 方法可能是构造这些值更简单的方式。但是，如果能把旋转角正弦、余弦值的计算提取出来，以便在多次调用此构造函数时复用，直接使用此构造函数可能会更高效。

### fromComponents

```dart
RSTransform.fromComponents({
  required double rotation,
  required double scale,
  required double anchorX,
  required double anchorY,
  required double translateX,
  required double translateY,
})
```

通过各个独立的分量创建一个 RSTransform。

`rotation` 参数以弧度给出旋转角。

`scale` 参数描述统一缩放系数。

`anchorX` 和 `anchorY` 参数给出旋转所围绕的点的坐标。

`translateX` 和 `translateY` 参数给出平移偏移量的坐标。

此构造函数会先计算出 [RSTransform.new] 构造函数所需的参数，再交由该构造函数实际创建对象。如果需要创建大量 [RSTransform] 对象，并且能够把旋转角正弦、余弦值的计算（每次调用此构造函数都会重新计算）提取出来，在多个 [RSTransform] 对象间复用，那么直接使用更底层的 [RSTransform.new] 构造函数可能会更高效。

## 实例属性

### scos

无设置器（no setter）
旋转角的余弦值乘以缩放系数。

### ssin

无设置器（no setter）
旋转角的正弦值乘以同一个缩放系数。

### tx

无设置器（no setter）
平移的 x 坐标，减去 [scos] 乘以旋转点 x 坐标的值，再加上 [ssin] 乘以旋转点 y 坐标的值。

### ty

无设置器（no setter）
平移的 y 坐标，减去 [ssin] 乘以旋转点 x 坐标的值，再减去 [scos] 乘以旋转点 y 坐标的值。
