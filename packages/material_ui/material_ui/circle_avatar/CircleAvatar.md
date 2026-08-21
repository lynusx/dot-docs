---
title: CircleAvatar
slug: CircleAvatar-class
---

一个代表用户的圆形组件。

通常用于显示用户的头像图片，如果没有此类图片，则显示用户的姓名首字母。为保持一致性，同一用户的姓名首字母应始终搭配相同的背景色。

如果 [foregroundImage] 加载失败，则使用 [backgroundImage]；如果 [backgroundImage] 也加载失败，则使用 [backgroundColor]。

如果 [backgroundImage] 为 null，则 [onBackgroundImageError] 参数也必须为 null；如果 [foregroundImage] 为 null，则 [onForegroundImageError] 参数也必须为 null。

<callout-box>

如果该头像需要显示图片，应通过 [backgroundImage] 属性来指定图片：

```dart
CircleAvatar(
  backgroundImage: NetworkImage(userAvatarUrl),
)
```

</callout-box>

该图片会被裁剪为圆形。

<callout-box>

如果该头像只需要显示用户的姓名首字母，通常使用一个 [Text] 组件作为 [child]，并配合 [backgroundColor] 来提供：

```dart
CircleAvatar(
  backgroundColor: Colors.brown.shade800,
  child: const Text('AH'),
)
```

</callout-box>

另请参阅：

- [Chip]，用于以较长形式表示用户或概念。
- [ListTile]，可以将一个图标（例如 [CircleAvatar]）与一些文本组合成固定高度的列表项。
- <https://material.io/design/components/chips.html#input-chips>

## 构造函数

### new

```dart
const CircleAvatar({
  super.key,
  Widget? child,
  Color? backgroundColor,
  ImageProvider? backgroundImage,
  ImageProvider? foregroundImage,
  ImageErrorListener? onBackgroundImageError,
  ImageErrorListener? onForegroundImageError,
  Color? foregroundColor,
  double? radius,
  double? minRadius,
  double? maxRadius,
})
```

创建一个代表用户的圆形组件。

## 实例属性

### backgroundColor

用于填充圆形的颜色。更改背景色会使该头像动画过渡到新的颜色。

如果未指定 [backgroundColor] 且 [ThemeData.useMaterial3] 为 true，则使用 [ColorScheme.primaryContainer]；否则，深色前景色搭配主题的 [ThemeData.primaryColorLight]，浅色前景色搭配 [ThemeData.primaryColorDark]。

### backgroundImage

圆形的背景图片。更改背景图片会使该头像动画过渡到新的图片。

通常用作 [foregroundImage] 的后备图片。

如果该 [CircleAvatar] 需要显示用户的姓名首字母，请改用 [child]。

### child

此组件在组件树中下方的子组件。

通常是一个 [Text] 组件。如果该 [CircleAvatar] 需要显示图片，请改用 [backgroundImage]。

### foregroundColor

圆形内文本的默认颜色。

如果未指定 [backgroundColor]，默认使用主文本主题颜色。

如果未指定 [foregroundColor] 且 [ThemeData.useMaterial3] 为 true，则使用 [ColorScheme.onPrimaryContainer]；否则，深色背景搭配主题的 [ThemeData.primaryColorLight]，浅色背景搭配 [ThemeData.primaryColorDark]。

### foregroundImage

圆形的前景图片。

通常用作用户头像图片。如需后备图片，请使用 [backgroundImage]。

### maxRadius

该头像的最大尺寸，以半径（直径的一半）表示。

如果指定了 [maxRadius]，则不能同时指定 [radius]。

默认值为 [double.infinity]。

约束变化会有动画效果，但由环境本身变化引起的尺寸变化不会有动画效果。例如，当 [CircleAvatar] 处于无约束环境中时，将 [maxRadius] 从 10 改为 20，会使该头像以动画形式从直径 20 像素过渡到直径 40 像素。但如果 [maxRadius] 为 40，且该 [CircleAvatar] 的父级 [SizedBox] 的尺寸瞬间从 20 像素变为 40 像素，则该尺寸会立即跳变为 40 像素。

### minRadius

该头像的最小尺寸，以半径（直径的一半）表示。

如果指定了 [minRadius]，则不能同时指定 [radius]。

默认值为零。

约束变化会有动画效果，但由环境本身变化引起的尺寸变化不会有动画效果。例如，当 [CircleAvatar] 处于无约束环境中时，将 [minRadius] 从 10 改为 20，会使该头像以动画形式从直径 20 像素过渡到直径 40 像素。但如果 [minRadius] 为 40，且该 [CircleAvatar] 的父级 [SizedBox] 的尺寸瞬间从 20 像素变为 40 像素，则该尺寸会立即跳变为 40 像素。

### onBackgroundImageError

加载 [backgroundImage] 时发生错误的可选错误回调。

### onForegroundImageError

加载 [foregroundImage] 时发生错误的可选错误回调。

### radius

该头像的尺寸，以半径（直径的一半）表示。

如果指定了 [radius]，则不能同时指定 [minRadius] 或 [maxRadius]。指定 [radius] 等同于将 [minRadius] 和 [maxRadius] 都指定为 [radius] 的值。

如果 [minRadius] 和 [maxRadius] 均未指定，默认值为 20 逻辑像素。这是搭配 [ListTile.leading] 使用的合适尺寸。

[radius] 的变化会有动画效果（包括从显式的 [radius] 切换到 [minRadius]/[maxRadius] 组合，或反之）。
</content>
