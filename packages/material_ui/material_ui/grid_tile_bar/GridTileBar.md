---
title: GridTileBar
slug: GridTileBar-class
---

用于 Material Design [GridTile] 的标题栏。

通常用于在 [GridTile] 上添加一行或两行的标题栏或页脚。

如需单行标题栏，包含一个 [title] 组件即可。如需添加第二行，还需包含一个 [subtitle] 组件。使用 [leading] 或 [trailing] 可添加图标。

另请参阅：

- [GridTile]
- <https://material.io/design/components/image-lists.html#anatomy>

## 构造函数

### new

```dart
const GridTileBar({
  super.key,
  Color? backgroundColor,
  Widget? leading,
  Widget? title,
  Widget? subtitle,
  Widget? trailing,
})
```

创建一个网格图块标题栏（grid tile bar）。

通常与 [GridTile] 配合使用。

## 实例属性

### backgroundColor

绘制在子组件后面的颜色。

默认值为透明。

### leading

显示在标题前面的组件。

通常是 [Icon] 或 [IconButton] 组件。

### subtitle

显示在标题下方的附加内容。

通常是 [Text] 组件。

### title

列表项的主要内容。

通常是 [Text] 组件。

### trailing

显示在标题后面的组件。

通常是 [Icon] 或 [IconButton] 组件。
