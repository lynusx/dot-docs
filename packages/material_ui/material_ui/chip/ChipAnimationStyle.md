---
title: ChipAnimationStyle
slug: ChipAnimationStyle-class
---

A helper class that overrides the default chip animation parameters.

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

Creates an instance of Chip Animation Style class.

## 实例属性

### avatarDrawerAnimation

If [avatarDrawerAnimation] with duration or reverse duration is provided, it will be used to override the chip checkmark animation duration. If it is null, then default duration will be 150ms.

### deleteDrawerAnimation

If [deleteDrawerAnimation] with duration or reverse duration is provided, it will be used to override the chip delete icon animation duration. If it is null, then default duration will be 150ms.

### enableAnimation

If [enableAnimation] with duration or reverse duration is provided, it will be used to override the chip enable and disable animation durations. If it is null, then default duration will be 75ms.

### selectAnimation

If [selectAnimation] with duration or reverse duration is provided, it will be used to override the chip select and unselect animation durations. If it is null, then default duration will be 195ms.
