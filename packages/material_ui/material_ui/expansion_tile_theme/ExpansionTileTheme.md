---
title: ExpansionTileTheme
slug: ExpansionTileTheme-class
---

覆盖其 [ExpansionTile] 后代组件的默认 [ExpansionTileTheme]。

另请参阅：

- [ExpansionTileThemeData]，用于配置此主题。
- [ThemeData.expansionTileTheme]，可用于覆盖整体 [Theme] 下 [ExpansionTile] 的默认 [ExpansionTileTheme]。

## 构造函数

### new

```dart
const ExpansionTileTheme({
  super.key,
  required ExpansionTileThemeData data,
  required super.child,
})
```

将给定的主题 [data] 应用于 [child]。

## 静态方法

### of

```dart
ExpansionTileThemeData of(BuildContext context)
```

从距离最近的祖先 [ExpansionTileTheme] 中获取 [ExpansionTileThemeData]。

如果没有外围的 [ExpansionTileTheme] 组件，则使用 [ThemeData.expansionTileTheme]。

典型用法如下：

```dart
ExpansionTileThemeData theme = ExpansionTileTheme.of(context);
```

## 实例属性

### data

为后代 [ExpansionTile] 组件指定颜色、对齐方式和文本样式值。
