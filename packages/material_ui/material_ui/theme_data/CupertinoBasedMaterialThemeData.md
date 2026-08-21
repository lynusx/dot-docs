---
title: CupertinoBasedMaterialThemeData
slug: CupertinoBasedMaterialThemeData-class
---

此类用于创建一个 Material 主题，其配色方案基于 [CupertinoThemeData] 中的颜色生成。它仅适用于 Material 组件在组件树中找不到 Material 主题、但能找到 Cupertino 主题的情况。最常见的场景是 Material 组件被用在 [CupertinoApp] 内部。

除了颜色之外，此主题会使用 Material [ThemeData] 中的所有默认值，因此如果需要进一步自定义，最好在 [CupertinoApp] 上方手动添加一个 Material [Theme]。

## 构造函数

### new

```dart
CupertinoBasedMaterialThemeData({required CupertinoThemeData themeData})
```

创建一个 Material 主题，其配色方案基于 [CupertinoThemeData] 中的颜色生成。

## 实例属性

### materialTheme

基于现有 [CupertinoThemeData] 生成颜色的 Material 主题数据。
