---
title: ColorFilter
slug: ColorFilter-class
---

对绘制形状或将某个图层与特定 [Paint] 合成时应用的颜色滤镜的描述。颜色滤镜是一个接收两种颜色、输出一种颜色的函数。在合成期间应用时，它会在整个图层与目标合并之前，独立应用于所绘图层的每个像素。

此类的实例通过 [Paint] 对象上的 [Paint.colorFilter] 使用。

## 构造函数

### linearToSrgbGamma

```dart
const ColorFilter.linearToSrgbGamma()
```

构造一个将 sRGB 伽马曲线应用到 RGB 通道的颜色滤镜。

### matrix

```dart
const ColorFilter.matrix(List<double> matrix)
```

从一个 4x5 的行主序矩阵构造一个颜色滤镜。该矩阵会被解读为一个 5x5 矩阵，其中第五行为单位配置。

每个像素的颜色值（表示为 `[R, G, B, A]`）都会与该矩阵相乘，得到新的颜色：

| R' | | a00 a01 a02 a03 a04 | | R | | G' | | a10 a11 a12 a13 a14 | | G | | B' | = | a20 a21 a22 a23 a24 | * | B | | A' | | a30 a31 a32 a33 a34 | | A | | 1 | | 0 0 0 0 1 | | 1 |

矩阵按行主序排列，平移列以 0...255 的非归一化空间指定。例如，单位矩阵为：

```dart
const ColorFilter identity = ColorFilter.matrix(<double>[
  1, 0, 0, 0, 0,
  0, 1, 0, 0, 0,
  0, 0, 1, 0, 0,
  0, 0, 0, 1, 0,
]);
```

## 示例

一个反色（inversion）颜色矩阵：

```dart
const ColorFilter invert = ColorFilter.matrix(<double>[
  -1,  0,  0, 0, 255,
   0, -1,  0, 0, 255,
   0,  0, -1, 0, 255,
   0,  0,  0, 1,   0,
]);
```

一个棕褐色调（sepia-toned）颜色矩阵（数值依据 [Filter Effects 规范](https://www.w3.org/TR/filter-effects-1/#sepiaEquivalent)）：

```dart
const ColorFilter sepia = ColorFilter.matrix(<double>[
  0.393, 0.769, 0.189, 0, 0,
  0.349, 0.686, 0.168, 0, 0,
  0.272, 0.534, 0.131, 0, 0,
  0,     0,     0,     1, 0,
]);
```

一个灰度颜色滤镜（数值依据 [Filter Effects 规范](https://www.w3.org/TR/filter-effects-1/#grayscaleEquivalent)）：

```dart
const ColorFilter greyscale = ColorFilter.matrix(<double>[
  0.2126, 0.7152, 0.0722, 0, 0,
  0.2126, 0.7152, 0.0722, 0, 0,
  0.2126, 0.7152, 0.0722, 0, 0,
  0,      0,      0,      1, 0,
]);
```

### mode

```dart
const ColorFilter.mode(Color color, BlendMode blendMode)
```

创建一个应用第二个参数给出的混合模式的颜色滤镜。源颜色是第一个参数给出的颜色，目标颜色是被合成图层的颜色。

此滤镜的输出随后会根据 [Paint.blendMode]，以该滤镜的输出作为源、以背景作为目标，合成到背景中。

### saturation

```dart
ColorFilter.saturation(double saturation)
```

创建一个将给定饱和度应用到 RGB 通道的颜色滤镜。

### srgbToLinearGamma

```dart
const ColorFilter.srgbToLinearGamma()
```

创建一个将 sRGB 伽马曲线的反函数应用到 RGB 通道的颜色滤镜。
