---
title: ChipAnimationStyle
slug: ChipAnimationStyle-class
---

一个辅助类，用于覆盖纸片的默认动画参数。

## 构造函数

### new

```dart
ChipAnimationStyle({
  AnimationStyle? enableAnimation,
  AnimationStyle? selectAnimation,
  AnimationStyle? avatarDrawerAnimation,
  AnimationStyle? deleteDrawerAnimation,
})
```

创建一个 Chip Animation Style 类的实例。

## 实例属性

### avatarDrawerAnimation

如果提供了带有持续时间或反向持续时间的 [avatarDrawerAnimation]，将用它覆盖纸片对勾标记的动画持续时间。如果为空，默认持续时间为 150 毫秒。

### deleteDrawerAnimation

如果提供了带有持续时间或反向持续时间的 [deleteDrawerAnimation]，将用它覆盖纸片删除图标的动画持续时间。如果为空，默认持续时间为 150 毫秒。

### enableAnimation

如果提供了带有持续时间或反向持续时间的 [enableAnimation]，将用它覆盖纸片启用和禁用动画的持续时间。如果为空，默认持续时间为 75 毫秒。

### selectAnimation

如果提供了带有持续时间或反向持续时间的 [selectAnimation]，将用它覆盖纸片选中和取消选中动画的持续时间。如果为空，默认持续时间为 195 毫秒。
