---
title: RenderSliverVariedExtentList
slug: RenderSliverVariedExtentList-class
---

一个 Sliver，以线性数组的形式排列多个具有相应主轴范围的盒子子组件。

## 构造函数

### new

```dart
RenderSliverVariedExtentList({
  required RenderSliverBoxChildManager childManager,
  required ItemExtentBuilder itemExtentBuilder,
})
```

创建一个包含多个盒子子组件的 Sliver，这些子组件在主轴方向上具有显式的范围。
