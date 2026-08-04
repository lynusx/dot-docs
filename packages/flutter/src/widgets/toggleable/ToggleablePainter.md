---
title: ToggleablePainter
slug: ToggleablePainter-class
---

A base class for a [CustomPainter] that may be passed to [ToggleableStateMixin.buildToggleable] to draw the visual representation of a Toggleable.

Subclasses must implement the [paint] method to draw the actual visuals of the Toggleable.

If drawing a radial ink reaction is desired (in Material Design for example), subclasses may call [paintRadialReaction] in their [paint] method.

## 实例属性

### activeColor
no setter
The color that should be used in the active state (i.e., when [ToggleableStateMixin.value] is true).

For example, a checkbox should use this color when checked.

### downPosition
no setter
The [Offset] within the Toggleable at which a pointer touched the Toggleable.

This is null if currently no pointer is touching the Toggleable.

Usually set to [ToggleableStateMixin.downPosition].

### focusColor
no setter
The color that should be used for the reaction when [isFocused] is true.

Used when the toggleable needs to change the reaction color/transparency, when it has focus.

### hoverColor
no setter
The color that should be used for the reaction when [isHovered] is true.

Used when the toggleable needs to change the reaction color/transparency, when it is being hovered over.

### inactiveColor
no setter
The color that should be used in the inactive state (i.e., when [ToggleableStateMixin.value] is false).

For example, a checkbox should use this color when unchecked.

### inactiveReactionColor
no setter
The color that should be used for the reaction when the toggleable is inactive.

Used when the toggleable needs to change the reaction color/transparency that is displayed when the toggleable is inactive and tapped.

### isActive
no setter
Determines whether the toggleable shows as active.

### isFocused
no setter
True if this toggleable has the input focus.

### isHovered
no setter
True if this toggleable is being hovered over by a pointer.

### position
no setter
The visual value of the control.

Usually set to [ToggleableStateMixin.position].

### reaction
no setter
The visual value of the radial reaction animation.

Usually set to [ToggleableStateMixin.reaction].

### reactionColor
no setter
The color that should be used for the reaction when the toggleable is active.

Used when the toggleable needs to change the reaction color/transparency that is displayed when the toggleable is active and tapped.

### reactionFocusFade
no setter
Controls the radial reaction's opacity animation for focus changes.

Usually set to [ToggleableStateMixin.reactionFocusFade].

### reactionHoverFade
no setter
Controls the radial reaction's opacity animation for hover changes.

Usually set to [ToggleableStateMixin.reactionHoverFade].

### splashRadius
no setter
The splash radius for the radial reaction.

## 实例方法

### paintRadialReaction

```dart
void paintRadialReaction({
  required Canvas canvas,
  Offset offset = Offset.zero,
  required Offset origin,
})
```

Used by subclasses to paint the radial ink reaction for this control.

The reaction is painted on the given canvas at the given offset. The origin is the center point of the reaction (usually distinct from the [downPosition] at which the user interacted with the control).

