---
title: GridTile
slug: GridTile-class
---

Material Design 网格列表中的一个方块。

网格列表是由多个方块以纵横排列构成的 [GridView]。每个方块通常包含一些视觉效果丰富的内容（例如图片），并在 [header] 或 [footer] 中搭配一个 [GridTileBar]。

另请参阅：

- [GridView]，一个可滚动的方块网格。
- [GridTileBar]，通常用于 [header] 或 [footer] 中。
- <https://material.io/design/components/image-lists.html>

## 构造函数

### new

```dart
const GridTile({
  super.key,
  Widget? header,
  Widget? footer,
  required Widget child,
})
```

创建一个网格方块。

必须有一个子组件。通常不会同时具有 header 和 footer。

## 实例属性

### child

填充该方块的组件。

{@macro flutter.widgets.ProxyWidget.child}

### footer

在此网格方块底部显示的组件。

通常是一个 [GridTileBar]。

### header

在此网格方块顶部显示的组件。

通常是一个 [GridTileBar]。
