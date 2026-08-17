---
title: TileMode
slug: TileMode-enum
---

定义如何处理渐变或图像滤镜定义边界之外的区域。

## 对渐变的作用

渐变通过一些特定的边界来定义内部区域和外部区域，`TileMode` 控制如何确定这些边界之外区域的颜色：

- **线性渐变**：内部区域是两个点（在渐变 API 中通常称为 `start` 和 `end`）之间的区域，更准确地说，是与这两点连线相垂直的两条平行线之间的区域。此区域之外的颜色由 `TileMode` 确定。

- **径向渐变**：内部区域是由圆心和半径定义的圆盘。该圆盘之外的颜色由 `TileMode` 确定。

- **扫描渐变**：内部区域是 `startAngle` 和 `endAngle` 之间的角度扇形。该扇形之外的颜色由 `TileMode` 确定。

## 对图像滤镜的作用

在应用需要从图像边界之外采样颜色的滤镜（如模糊）时，`TileMode` 定义了如何确定这些边界外的采样值：

- 它控制当滤镜需要从原始图像之外的区域采样时使用的颜色值。
- 这对于图像边缘附近的模糊等效果尤其重要。

另请参阅：

- [painting.Gradient]，[LinearGradient] 和 [RadialGradient] 的父类，被 [BoxDecoration] 等使用，在相对坐标系下工作，可按需为特定的 [Rect] 创建代表渐变的 [Shader]。
- [dart:ui.Gradient]，直接处理 [Paint.shader] 属性时使用的底层类，提供 [Gradient.linear] 和 [Gradient.radial] 构造函数。
- [dart:ui.ImageFilter.blur]，一种有时需要从图像之外读取采样值、以便与图像边缘附近像素组合的 ImageFilter。

## 枚举值

### clamp

边界之外的采样值会被限制为内部区域中最接近的颜色。

对于渐变，这意味着内部区域之外的区域会用色标列表中最靠近该区域一端的颜色绘制。

具体到扫描渐变，[startAngle] 和 [endAngle] 定义的角度扇形之外的整个区域，都会用色标列表中最靠近该区域一端的颜色绘制。

图像滤镜会用最近的边缘像素替代任何取自源图像之外的采样值。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_clamp_linear.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_clamp_radial.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_clamp_sweep.png)

### repeated

边界之外的采样值会从定义区域的另一端开始重复。

对于渐变，这种技术就好比 0.0 到 1.0 之间的色标点会依次从 1.0 到 2.0、2.0 到 3.0 不断重复（对于线性渐变，负方向上也同样从 -1.0 到 0.0、-2.0 到 -1.0 依此类推）。

对于扫描渐变，在超出 [endAngle] 或早于 [startAngle] 的角度范围内，渐变图案会沿相同方向（顺时针）重复。

图像滤镜会把其源图像当作在读取所用的扩大采样空间中平铺，每个平铺块的方向都与基础图像相同。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_repeated_linear.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_repeated_radial.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_repeated_sweep.png)

### mirror

边界之外的采样值会在定义区域上来回镜像。

对于渐变，这种技术就好比 0.0 到 1.0 之间的色标点先从 2.0 反向重复到 1.0，再正向重复到 2.0 到 3.0，然后再反向重复到 4.0 到 3.0，依此类推（对于线性渐变，负方向上也类似）。

对于扫描渐变，当角度超出 [endAngle] 或小于 [startAngle] 时，渐变图案会来回镜像。

图像滤镜会把其源图像视为在读取所用的采样空间中，沿正向与反向、或上下方向交替平铺。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_mirror_linear.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_mirror_radial.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_mirror_sweep.png)

### decal

边界之外的采样值会被当作透明黑色处理。

渐变会在径向渐变圆之外、线性渐变内部区域边界平行线之外，或扫描渐变角度扇形之外的任何区域渲染为透明。

对于扫描渐变，只有 [startAngle] 和 [endAngle] 之间的扇形区域会被绘制，其余区域全部透明。

图像滤镜会用透明黑色替代任何必须从源图像之外读取的采样值。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_decal_linear.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_decal_radial.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_decal_sweep.png)
