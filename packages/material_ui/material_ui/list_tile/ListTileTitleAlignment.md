---
title: ListTileTitleAlignment
slug: ListTileTitleAlignment-enum
---

定义 [ListTile.leading] 和 [ListTile.trailing] 相对于 [ListTile] 标题（[ListTile.title] 和 [ListTile.subtitle]）的垂直对齐方式。

另请参阅：

- [ListTile.titleAlignment]，用于配置单个 [ListTile] 的标题对齐方式。
- [ListTileThemeData.titleAlignment]，用于配置某个 [ListTileTheme] 下所有 [ListTile] 的标题对齐方式。
- [ThemeData.listTileTheme]，用于为整个应用配置 [ListTileTheme]。

## 枚举值

### threeLine

如果 [ListTile.isThreeLine] 为 true，[ListTile.leading] 和 [ListTile.trailing] 组件的顶部会被放置在 [ListTile.title] 顶部下方 [ListTile.minVerticalPadding] 处；否则，它们会相对于 [ListTile.title] 和 [ListTile.subtitle] 组件居中对齐。

当 [ThemeData.useMaterial3] 为 true 时，这是默认值。

### titleHeight

如果 [ListTile] 的整体高度大于 72，[ListTile.leading] 和 [ListTile.trailing] 组件的顶部会被放置在 [ListTile.title] 组件顶部下方 16 像素处；否则，[ListTile.trailing] 组件会相对于 [ListTile.title] 和 [ListTile.subtitle] 组件居中对齐，而 [ListTile.leading] 组件会被放置在 [ListTile.title] 顶部下方 16 像素处，或与 [ListTile.title] 居中对齐——取两者中能让 [ListTile.leading] 更靠近 [ListTile.title] 顶部边缘的那种方式。

当 [ThemeData.useMaterial3] 为 false 时，这是默认值。

### top

[ListTile.leading] 和 [ListTile.trailing] 组件的顶部会被放置在 [ListTile.title] 顶部下方 [ListTile.minVerticalPadding] 处。

### center

[ListTile.leading] 和 [ListTile.trailing] 组件会相对于 [ListTile] 的标题居中对齐。

### bottom

[ListTile.leading] 和 [ListTile.trailing] 组件的底部会被放置在 [ListTile] 标题底部上方 [ListTile.minVerticalPadding] 处。
