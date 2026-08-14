---
title: MultiPreviewThemeData
slug: MultiPreviewThemeData-class
---

一个 [PreviewThemeData]，按顺序依次应用多个主题，列表中的第一个主题作为最外层的包装器。

## 构造函数

### new

```dart
const MultiPreviewThemeData(List<PreviewThemeData> themes)
```

创建一个 [MultiPreviewThemeData]，按顺序应用 [themes]，从第一个（最外层）到最后一个（最内层）依次嵌套。

## 实例属性

### themes

要应用的主题列表。
