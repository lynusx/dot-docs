---
title: ResizeImagePolicy
slug: ResizeImagePolicy-enum
---

配置 [ResizeImage] 的行为。

在 [ResizeImage.policy] 中使用，用于影响 [ResizeImage.width] 和 [ResizeImage.height] 属性的解读方式。

## 枚举值

### exact

将图片精确调整为 [ResizeImage.width] 和 [ResizeImage.height] 指定的宽度和高度。

如果 [ResizeImage.width] 和 [ResizeImage.height] 都不为 null，输出图片将具有指定的宽度和高度（以及对应的宽高比），无论其是否与源图片的固有宽高比一致。这种情况类似于 [BoxFit.fill]。

如果 `width` 和 `height` 中只有一个不为 null，输出图片将按相应的宽度或高度进行缩放，另一维度会取维持图片原始宽高比所需的值。这两种情况分别类似于 [BoxFit.fitWidth] 和 [BoxFit.fitHeight]。

如果 [ResizeImage.allowUpscaling] 为 false（默认值），输出图片的宽度和高度都会分别被限制在图片固有宽度和高度以内。这可能导致最终宽高比与目标宽度和高度所指定的宽高比不同（例如高度被向下限制，而宽度没有）。

## 示例

下面的示例展示了 [ResizeImagePolicy.exact] 在各种场景下的效果。每个示例中，源图片尺寸为 300x200（横向），红色方框为 150x150 的正方形，绿色方框为 400x400 的正方形。

<table> <tr> <td>场景</td> <td>输出</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  width: 150,
  height: 150,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_exact_150x150_false.png)

</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  width: 150,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_exact_150xnull_false.png)

</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  height: 150,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_exact_nullx150_false.png)

</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  width: 400,
  height: 400,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_exact_400x400_false.png)

</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  width: 400,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_exact_400xnull_false.png)

</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  height: 400,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_exact_nullx400_false.png)

</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  width: 400,
  height: 400,
  allowUpscaling: true,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_exact_400x400_true.png)

</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  width: 400,
  allowUpscaling: true,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_exact_400xnull_true.png)

</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  height: 400,
  allowUpscaling: true,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_exact_nullx400_true.png)

</td> </tr> </table>

### fit

根据需要缩放图片，确保其在保持宽高比的同时，恰好适配 [ResizeImage.width] 和 [ResizeImage.height] 指定的边界框。

如果 [ResizeImage.allowUpscaling] 为 true，图片会被放大或缩小以最佳适配边界框；否则图片只会被缩小，不会被放大。

这在概念上类似于 [BoxFit.contain]。

## 示例

下面的示例展示了 [ResizeImagePolicy.fit] 在各种场景下的效果。每个示例中，源图片尺寸为 300x200（横向），红色方框为 150x150 的正方形，绿色方框为 400x400 的正方形。

<table> <tr> <td>场景</td> <td>输出</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  policy: ResizeImagePolicy.fit,
  width: 150,
  height: 150,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_fit_150x150_false.png)

</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  policy: ResizeImagePolicy.fit,
  width: 150,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_fit_150xnull_false.png)

</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  policy: ResizeImagePolicy.fit,
  height: 150,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_fit_nullx150_false.png)

</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  policy: ResizeImagePolicy.fit,
  width: 400,
  height: 400,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_fit_400x400_false.png)

</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  policy: ResizeImagePolicy.fit,
  width: 400,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_fit_400xnull_false.png)

</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  policy: ResizeImagePolicy.fit,
  height: 400,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_fit_nullx400_false.png)

</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  policy: ResizeImagePolicy.fit,
  width: 400,
  height: 400,
  allowUpscaling: true,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_fit_400x400_true.png)

</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  policy: ResizeImagePolicy.fit,
  width: 400,
  allowUpscaling: true,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_fit_400xnull_true.png)

</td> </tr> <tr> <td>

```dart
const ResizeImage(
  AssetImage('dragon_cake.jpg'),
  policy: ResizeImagePolicy.fit,
  height: 400,
  allowUpscaling: true,
)
```

</td> <td>

![](https://flutter.github.io/assets-for-api-docs/assets/painting/resize_image_policy_fit_nullx400_true.png)

</td> </tr> </table>
