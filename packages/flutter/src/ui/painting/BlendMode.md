---
title: BlendMode
slug: BlendMode-enum
---

在画布上绘制时使用的算法。

在画布上绘制形状或图像时，可以使用不同的算法来混合像素。[BlendMode] 的各个取值指定了这些不同的算法。

每种算法都有两个输入：_源（source）_，即正在绘制的图像；_目标（destination）_，即源图像要合成到的那个图像。目标通常被理解为*背景*。源和目标都有四个颜色通道：红、绿、蓝、alpha（透明度），通常用 0.0 到 1.0 范围内的数字表示。算法的输出同样有这四个通道，其值由源和目标计算得出。

下面每个取值的文档都描述了该算法的工作方式。每种情况都配有一张展示源图像与目标图像混合结果的图片。在这些图片中，目标由一张带水平线条、不透明的风景照片表示，源由一张带竖直线条（旋转后的同一组线条）以及一张小鸟剪贴画图案的图片表示。[src] 模式只显示源图像，[dst] 模式只显示目标图像。下面的文档中，透明度用棋盘格图案表示。[clear] 模式会丢弃源和目标，结果完全透明（用纯棋盘格图案表示）。

这些图片中的水平和垂直色条依次展示：不同不透明度下的红、绿、蓝通道；不同不透明度下三个颜色通道叠加的效果；不透明度不同但三个颜色通道都为零的效果；两条展示红/绿/蓝重复渐变的色条（第一条完全不透明，第二条部分不透明）；最后一条三个颜色通道都为零、但不透明度呈重复渐变的色条。

## 在 [Canvas] API 中的应用

使用 [Canvas.saveLayer] 和 [Canvas.restore] 时，传给 [Canvas.saveLayer] 的 [Paint] 的混合模式会在调用 [Canvas.restore] 时生效。每次调用 [Canvas.saveLayer] 都会引入一个新图层，形状和图像会绘制在其上；调用 [Canvas.restore] 时，该图层会合成到父图层上，其中源是最近绘制的形状和图像，目标是父图层。（对于第一次调用 [Canvas.saveLayer]，父图层就是画布本身。）

另请参阅：

- [Paint.blendMode]，使用 [BlendMode] 来定义合成策略。

## 枚举值

### clear

丢弃源和目标图像，不留下任何内容。

对应 Porter-Duff 中的 "clear" 运算符。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_clear.png)

### src

丢弃目标图像，只绘制源图像。

从概念上讲，先清空目标，再绘制源图像。

对应 Porter-Duff 中的 "Copy" 运算符。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_src.png)

### dst

丢弃源图像，只绘制目标图像。

从概念上讲，源图像被丢弃，目标保持不变。

对应 Porter-Duff 中的 "Destination" 运算符。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_dst.png)

### srcOver

将源图像合成到目标图像之上。

这是默认值，代表最直观的情形：形状绘制在下方内容之上，透明区域会显露出目标图层。

对应 Porter-Duff 中的 "Source over Destination" 运算符，也称为画家算法（Painter's Algorithm）。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_srcOver.png)

### dstOver

将源图像合成到目标图像之下。

这与 [srcOver] 相反。

对应 Porter-Duff 中的 "Destination over Source" 运算符。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_dstOver.png)

当源图像本应在目标图像之前绘制、但实际无法做到时，此模式很有用。

### srcIn

只在两张图像重叠的区域显示源图像。目标图像不会被渲染，只被当作一个遮罩使用：目标的颜色通道被忽略，只有不透明度起作用。

如果想改为显示目标图像，可考虑使用 [dstIn]。

如果想反转遮罩的语义（只在目标不存在的区域显示源，而非目标存在的区域），可考虑使用 [srcOut]。

对应 Porter-Duff 中的 "Source in Destination" 运算符。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_srcIn.png)

### dstIn

只在两张图像重叠的区域显示目标图像。源图像不会被渲染，只被当作一个遮罩使用：源的颜色通道被忽略，只有不透明度起作用。

如果想改为显示源图像，可考虑使用 [srcIn]。

如果想反转遮罩的语义（只在目标存在的区域显示源，而非目标不存在的区域），可考虑使用 [dstOut]。

对应 Porter-Duff 中的 "Destination in Source" 运算符。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_dstIn.png)

### srcOut

只在两张图像不重叠的区域显示源图像。目标图像不会被渲染，只被当作一个遮罩使用：目标的颜色通道被忽略，只有不透明度起作用。

如果想改为显示目标图像，可考虑使用 [dstOut]。

如果想反转遮罩的语义（只在目标存在的区域显示源，而非目标不存在的区域），可考虑使用 [srcIn]。

对应 Porter-Duff 中的 "Source out Destination" 运算符。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_srcOut.png)

### dstOut

只在两张图像不重叠的区域显示目标图像。源图像不会被渲染，只被当作一个遮罩使用：源的颜色通道被忽略，只有不透明度起作用。

如果想改为显示源图像，可考虑使用 [srcOut]。

如果想反转遮罩的语义（只在源存在的区域显示目标，而非源不存在的区域），可考虑使用 [dstIn]。

对应 Porter-Duff 中的 "Destination out Source" 运算符。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_dstOut.png)

### srcATop

将源图像合成到目标图像之上，但只在与目标重叠的区域生效。

对应 Porter-Duff 中的 "Source atop Destination" 运算符。

这本质上是 [srcOver] 运算符，但输出的不透明度通道取自目标图像，而不是两张图像不透明度通道的组合。

如果想要目标在上、源在下的变体，参阅 [dstATop]。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_srcATop.png)

### dstATop

将目标图像合成到源图像之上，但只在与源重叠的区域生效。

对应 Porter-Duff 中的 "Destination atop Source" 运算符。

这本质上是 [dstOver] 运算符，但输出的不透明度通道取自源图像，而不是两张图像不透明度通道的组合。

如果想要源在上、目标在下的变体，参阅 [srcATop]。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_dstATop.png)

### xor

对源图像和目标图像应用按位 `xor`（异或）运算，两者重叠的区域会变为透明。

对应 Porter-Duff 中的 "Source xor Destination" 运算符。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_xor.png)

### plus

将源图像和目标图像的分量相加。

某张图像中某个像素的透明度会降低该图像对相应输出像素的贡献，就好像该像素在该图像中的颜色更暗一样。

对应 Porter-Duff 中的 "Source plus Destination" 运算符。

这是在两张图像之间实现交叉淡入淡出（cross-fade）的正确混合模式。设有两张图像 A 和 B，以及一个插值时间变量 _t_（从 0.0 到 1.0）。要实现两者之间的交叉淡入淡出，应使用 [BlendMode.srcOver] 以不透明度 1.0 - _t_ 将 A 绘制到一个新图层，再使用 [BlendMode.plus] 以不透明度 _t_ 将 B 绘制到同一图层的 A 之上。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_plus.png)

### modulate

将源图像和目标图像的颜色分量相乘。

结果只会是相同或更暗的颜色（乘以白色 1.0 不产生变化，乘以黑色 0.0 得到黑色）。

在合成两张不透明图像时，效果类似于在投影仪上叠加两张透明胶片。

如果想要同时也对 alpha 通道相乘的变体，可考虑使用 [multiply]。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_modulate.png)

另请参阅：

- [screen]，进行类似但相反的计算。
- [overlay]，结合 [modulate] 和 [screen]，偏向目标图像。
- [hardLight]，结合 [modulate] 和 [screen]，偏向源图像。

### screen

将源图像和目标图像分量的反相值相乘，再将结果反相。

反相分量意味着完全饱和的通道（不透明白色）被当作值 0.0，而通常被当作 0.0 的值（黑色、透明）被当作 1.0。

这本质上与 [modulate] 混合模式相同，只是在相乘之前先将颜色值反相，渲染前再将结果反相回来。

结果只会是相同或更亮的颜色（乘以黑色 1.0 不产生变化，乘以白色 0.0 得到白色）。同样，在 alpha 通道上，结果只会是更不透明的颜色。

其效果类似于两台投影仪同时向同一屏幕投射图像。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_screen.png)

另请参阅：

- [modulate]，进行类似的计算但不反相数值。
- [overlay]，结合 [modulate] 和 [screen]，偏向目标图像。
- [hardLight]，结合 [modulate] 和 [screen]，偏向源图像。

### overlay

在调整源图像和目标图像分量以偏向目标之后，再将其相乘。

具体来说：如果目标值较小，就用它乘以源值；如果源值较小，就用源值的反相值乘以目标值的反相值，再将结果反相。

反相分量意味着完全饱和的通道（不透明白色）被当作值 0.0，而通常被当作 0.0 的值（黑色、透明）被当作 1.0。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_overlay.png)

另请参阅：

- [modulate]，始终对数值相乘。
- [screen]，始终对数值的反相值相乘。
- [hardLight]，与 [overlay] 类似，但偏向源图像而非目标图像。

### darken

通过选取每个颜色通道中较小的值来合成源图像和目标图像。

输出图像的不透明度计算方式与 [srcOver] 相同。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_darken.png)

### lighten

通过选取每个颜色通道中较大的值来合成源图像和目标图像。

输出图像的不透明度计算方式与 [srcOver] 相同。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_lighten.png)

### colorDodge

用目标除以源的反相值。

反相分量意味着完全饱和的通道（不透明白色）被当作值 0.0，而通常被当作 0.0 的值（黑色、透明）被当作 1.0。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_colorDodge.png)

### colorBurn

用目标的反相值除以源，再将结果反相。

反相分量意味着完全饱和的通道（不透明白色）被当作值 0.0，而通常被当作 0.0 的值（黑色、透明）被当作 1.0。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_colorBurn.png)

### hardLight

在调整源图像和目标图像分量以偏向源之后，再将其相乘。

具体来说：如果源值较小，就用它乘以目标值；如果目标值较小，就用目标值的反相值乘以源值的反相值，再将结果反相。

反相分量意味着完全饱和的通道（不透明白色）被当作值 0.0，而通常被当作 0.0 的值（黑色、透明）被当作 1.0。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_hardLight.png)

另请参阅：

- [modulate]，始终对数值相乘。
- [screen]，始终对数值的反相值相乘。
- [overlay]，与 [hardLight] 类似，但偏向目标图像而非源图像。

### softLight

源值低于 0.5 时使用 [colorDodge]，高于 0.5 时使用 [colorBurn]。

产生的效果与 [overlay] 类似，但更柔和。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_softLight.png)

另请参阅：

- [color]，一种更细腻的着色效果。

### difference

每个通道用较大的值减去较小的值。

与黑色合成没有效果；与白色合成会反转另一张图像的颜色。

输出图像的不透明度计算方式与 [srcOver] 相同。

效果与 [exclusion] 类似，但更强烈。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_difference.png)

### exclusion

用两张图像之和减去两张图像乘积的两倍。

与黑色合成没有效果；与白色合成会反转另一张图像的颜色。

输出图像的不透明度计算方式与 [srcOver] 相同。

效果与 [difference] 类似，但更柔和。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_exclusion.png)

### multiply

将源图像和目标图像的分量相乘，包括 alpha 通道。

结果只会是相同或更暗的颜色（乘以白色 1.0 不产生变化，乘以黑色 0.0 得到黑色）。

由于 alpha 通道也参与相乘，其中一张图像中完全透明的像素（不透明度 0.0）会使输出中对应像素也完全透明。这与 [dstIn] 类似，但颜色会被组合在一起。

如果想要只对颜色相乘、不对 alpha 通道相乘的变体，可考虑使用 [modulate]。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_multiply.png)

### hue

取源图像的色相，以及目标图像的饱和度和明度。

效果是用源图像给目标图像染色。

输出图像的不透明度计算方式与 [srcOver] 相同。源图像中完全透明的区域，其色相取自目标图像。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_hue.png)

另请参阅：

- [color]，效果类似但更强烈，因为它同时应用了源图像的饱和度。
- [HSVColor]，允许使用色相而非 [Color] 的红/绿/蓝通道来表达颜色。

### saturation

取源图像的饱和度，以及目标图像的色相和明度。

输出图像的不透明度计算方式与 [srcOver] 相同。源图像中完全透明的区域，其饱和度取自目标图像。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_saturation.png)

另请参阅：

- [color]，同时还会应用源图像的色相。
- [luminosity]，将源图像的明度应用到目标图像。

### color

取源图像的色相和饱和度，以及目标图像的明度。

效果是用源图像给目标图像染色。

输出图像的不透明度计算方式与 [srcOver] 相同。源图像中完全透明的区域，其色相和饱和度取自目标图像。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_color.png)

另请参阅：

- [hue]，效果类似但较弱。
- [softLight]，同样是一种染色效果，但也会给白色染色。
- [saturation]，只应用源图像的饱和度。

### luminosity

取源图像的明度，以及目标图像的色相和饱和度。

输出图像的不透明度计算方式与 [srcOver] 相同。源图像中完全透明的区域，其明度取自目标图像。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/blend_mode_luminosity.png)

另请参阅：

- [saturation]，将源图像的饱和度应用到目标图像。
- [ImageFilter.blur]，可与 [BackdropFilter] 搭配使用，实现相关的效果。
