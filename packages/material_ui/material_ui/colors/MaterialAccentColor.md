---
title: MaterialAccentColor
slug: MaterialAccentColor-class
---

定义单一强调色，以及该强调色的四种深浅色调组成的色板。

颜色的深浅色调通过索引来标识，索引越小颜色越浅，索引越大颜色越深。共有四个有效索引：100、200、400 和 700。此颜色的值应与索引 200 的值以及 [shade200] 相同。

另请参阅：

- [Colors]，定义了所有标准的 material 颜色。
- <https://material.io/go/design-theming#color-color-schemes>

## 构造函数

### new

```dart
const MaterialAccentColor(super.primary, super.swatch)
```

创建一个色板，包含适用于强调色的多种深浅色调。

## 实例属性

### shade100

no setter
最浅的色调。

### shade200

no setter
默认色调。

### shade400

no setter
第二深的色调。

### shade700

no setter
最深的色调。
