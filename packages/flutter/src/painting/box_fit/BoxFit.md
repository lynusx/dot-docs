---
title: BoxFit
slug: BoxFit-enum
---

一个盒子应如何嵌入（inscribe）到另一个盒子中。

另请参阅：

- [applyBoxFit]，应用这些取值所定义的尺寸调整语义（但不包括对齐语义）。

## 枚举值

### fill

通过扭曲源的宽高比来填满目标盒子。

![](https://flutter.github.io/assets-for-api-docs/assets/painting/box_fit_fill.png)

### contain

在保证源完整包含于目标盒子内的前提下，尽可能放大。

![](https://flutter.github.io/assets-for-api-docs/assets/painting/box_fit_contain.png)

### cover

在保证覆盖整个目标盒子的前提下，尽可能缩小。

{@template flutter.painting.BoxFit.cover}
若要真正裁剪内容，需在 [FittedBox] 中配合此取值一起使用 `clipBehavior: Clip.hardEdge`。
{@endtemplate}

![](https://flutter.github.io/assets-for-api-docs/assets/painting/box_fit_cover.png)

### fitWidth

确保源的完整宽度都显示出来，无论这是否意味着源会在垂直方向上超出目标盒子。

{@macro flutter.painting.BoxFit.cover}

![](https://flutter.github.io/assets-for-api-docs/assets/painting/box_fit_fitWidth.png)

### fitHeight

确保源的完整高度都显示出来，无论这是否意味着源会在水平方向上超出目标盒子。

{@macro flutter.painting.BoxFit.cover}

![](https://flutter.github.io/assets-for-api-docs/assets/painting/box_fit_fitHeight.png)

### none

将源对齐到目标盒子内（默认居中），并丢弃源中超出该盒子的部分。

源图像不会被缩放。

{@macro flutter.painting.BoxFit.cover}

![](https://flutter.github.io/assets-for-api-docs/assets/painting/box_fit_none.png)

### scaleDown

将源对齐到目标盒子内（默认居中），如有需要，会将源缩小以确保其完全适配该盒子。

如果 `contain` 会缩小图像，则此取值与 `contain` 效果相同；否则与 `none` 效果相同。

![](https://flutter.github.io/assets-for-api-docs/assets/painting/box_fit_scaleDown.png)
