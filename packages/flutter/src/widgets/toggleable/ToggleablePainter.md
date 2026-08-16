---
title: ToggleablePainter
slug: ToggleablePainter-class
---

一个 [CustomPainter] 的基类，可以传给 [ToggleableStateMixin.buildToggleable]，用于绘制 Toggleable 的视觉表现。

子类必须实现 [paint] 方法，以绘制 Toggleable 的实际视觉效果。

如果需要绘制放射状的墨水反应效果（radial ink reaction，例如在 Material Design 中），子类可以在其 [paint] 方法中调用 [paintRadialReaction]。

## 实例属性

### activeColor

无 setter
处于激活状态时（即 [ToggleableStateMixin.value] 为 true 时）应使用的颜色。

例如，复选框在选中时应使用此颜色。

### downPosition

无 setter
指针触碰 Toggleable 时，在其内部的 [Offset] 位置。

如果当前没有指针触碰 Toggleable，则为 null。

通常设置为 [ToggleableStateMixin.downPosition]。

### focusColor

无 setter
当 [isFocused] 为 true 时，反应效果应使用的颜色。

当 toggleable 获得焦点、需要改变反应效果的颜色/透明度时使用。

### hoverColor

无 setter
当 [isHovered] 为 true 时，反应效果应使用的颜色。

当指针悬停在 toggleable 上、需要改变反应效果的颜色/透明度时使用。

### inactiveColor

无 setter
处于未激活状态时（即 [ToggleableStateMixin.value] 为 false 时）应使用的颜色。

例如，复选框在未选中时应使用此颜色。

### inactiveReactionColor

无 setter
toggleable 处于未激活状态时，反应效果应使用的颜色。

当 toggleable 处于未激活状态并被点击时，用于改变所显示反应效果的颜色/透明度。

### isActive

无 setter
决定该 toggleable 是否显示为激活状态。

### isFocused

无 setter
该 toggleable 是否拥有输入焦点，为 true 表示拥有。

### isHovered

无 setter
是否有指针正悬停在该 toggleable 上，为 true 表示是。

### position

无 setter
该控件的视觉值。

通常设置为 [ToggleableStateMixin.position]。

### reaction

无 setter
放射状反应动画的视觉值。

通常设置为 [ToggleableStateMixin.reaction]。

### reactionColor

无 setter
toggleable 处于激活状态时，反应效果应使用的颜色。

当 toggleable 处于激活状态并被点击时，用于改变所显示反应效果的颜色/透明度。

### reactionFocusFade

无 setter
控制因焦点变化而产生的放射状反应不透明度动画。

通常设置为 [ToggleableStateMixin.reactionFocusFade]。

### reactionHoverFade

无 setter
控制因悬停变化而产生的放射状反应不透明度动画。

通常设置为 [ToggleableStateMixin.reactionHoverFade]。

### splashRadius

无 setter
放射状反应效果的溅射半径。

## 实例方法

### paintRadialReaction

```dart
void paintRadialReaction({
  required Canvas canvas,
  Offset offset = Offset.zero,
  required Offset origin,
})
```

供子类用于绘制该控件的放射状墨水反应效果。

反应效果会在给定的 canvas 上、给定的 offset 处绘制。origin 是反应效果的中心点（通常不同于用户与控件交互时的 [downPosition]）。
