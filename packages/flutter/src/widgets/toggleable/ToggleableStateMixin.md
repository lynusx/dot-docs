---
title: ToggleableStateMixin
slug: ToggleableStateMixin-mixin
---

A mixin for [StatefulWidget]s that implement toggleable controls with toggle animations (e.g. [Switch]es, [CupertinoSwitch]es, [Checkbox]es, [CupertinoCheckbox]es, [Radio]s, and [CupertinoRadio]s).

The mixin implements the logic for toggling the control (e.g. when tapped) and provides a series of animation controllers to transition the control from one state to another. It does not have any opinion about the visual representation of the toggleable widget. The visuals are defined by a [CustomPainter] passed to the [buildToggleable]. [State] objects using this mixin should call that method from their [build] method.

## 实例属性

### downPosition
no setter
The most recent [Offset] at which a pointer touched the Toggleable.

This is null if currently no pointer is touching the Toggleable or if [isInteractive] is false.

### isInteractive
no setter
Whether [value] of this control can be changed by user interaction.

The control is considered interactive if the [onChanged] callback is non-null. If the callback is null, then the control is disabled, and non-interactive. A disabled checkbox, for example, is displayed using a grey color and its value cannot be changed.

### onChanged
no setter
Called when the control changes value.

If the control is tapped, [onChanged] is called immediately with the new value.

The control is considered interactive (see [isInteractive]) if this callback is non-null. If the callback is null, then the control is disabled, and non-interactive. A disabled checkbox, for example, is displayed using a grey color and its value cannot be changed.

### position
no setter
The visual value of the control.

When the control is inactive, the [value] is false and this animation has the value 0.0. When the control is active, the value is either true or tristate is true and the value is null. When the control is active the animation has a value of 1.0. When the control is changing from inactive to active (or vice versa), [value] is the target value and this animation gradually updates from 0.0 to 1.0 (or vice versa).

### positionController
no setter
Used by subclasses to manipulate the visual value of the control.

Some controls respond to user input by updating their visual value. For example, the thumb of a switch moves from one position to another when dragged. These controls manipulate this animation controller to update their [position] and eventually trigger an [onChanged] callback when the animation reaches either 0.0 or 1.0.

### reaction
no setter
The visual value of the radial reaction animation.

Some controls have a radial ink reaction to user input. This animation controls the progress of these ink reactions.

To paint the actual radial reaction, [ToggleablePainter.paintRadialReaction] may be used.

### reactionAnimationDuration
no setter
The amount of time a circular ink response should take to expand to its full size if a radial reaction is drawn using [ToggleablePainter.paintRadialReaction].

### reactionController
no setter
Used by subclasses to control the radial reaction animation.

Some controls have a radial ink reaction to user input. This animation controller can be used to start or stop these ink reactions.

To paint the actual radial reaction, [ToggleablePainter.paintRadialReaction] may be used.

### reactionFocusFade
no setter
Controls the radial reaction's opacity animation for focus changes.

Some controls have a radial ink reaction to focus. This animation controls these ink reaction fade-ins and fade-outs.

To paint the actual radial reaction, [ToggleablePainter.paintRadialReaction] may be used.

### reactionHoverFade
no setter
Controls the radial reaction's opacity animation for hover changes.

Some controls have a radial ink reaction to pointer hover. This animation controls these ink reaction fade-ins and fade-outs.

To paint the actual radial reaction, [ToggleablePainter.paintRadialReaction] may be used.

### states
no setter
Describes the current [WidgetState] of the Toggleable.

The returned set will include:

- [WidgetState.disabled], if [isInteractive] is false
- [WidgetState.hovered], if a pointer is hovering over the Toggleable
- [WidgetState.focused], if the Toggleable has input focus
- [WidgetState.selected], if [value] is true or null

### tristate
no setter
If true, [value] can be true, false, or null, otherwise [value] must be true or false.

When [tristate] is true and [value] is null, then the control is considered to be in its third or "indeterminate" state.

### value
no setter
False if this control is "inactive" (not checked, off, or unselected).

If value is true then the control "active" (checked, on, or selected). If tristate is true and value is null, then the control is considered to be in its third or "indeterminate" state.

When the value changes, this object starts the [positionController] and [position] animations to animate the visual appearance of the control to the new value.

## 实例方法

### animateToValue

```dart
void animateToValue()
```

Runs the [position] animation to transition the Toggleable's appearance to match [value].

This method must be called whenever [value] changes to ensure that the visual representation of the Toggleable matches the current [value].

### buildToggleable

```dart
Widget buildToggleable({
  FocusNode? focusNode,
  ValueChanged<bool>? onFocusChange,
  bool autofocus = false,
  WidgetStateProperty<MouseCursor>? mouseCursor,
  required Size size,
  required CustomPainter painter,
})
```

Typically wraps a `painter` that draws the actual visuals of the Toggleable with logic to toggle it.

Use [buildToggleableWithChild] if one would like to provide a [Widget] instead of [CustomPainter].

If drawing a radial ink reaction is desired (in Material Design for example), consider providing a subclass of [ToggleablePainter] as a `painter`, which implements logic to draw a radial ink reaction for this control. The painter is usually configured with the [reaction], [position], [reactionHoverFade], and [reactionFocusFade] animation provided by this mixin. It is expected to draw the visuals of the Toggleable based on the current value of these animations. The animations are triggered by this mixin to transition the Toggleable from one state to another.

Material Toggleables must provide a [mouseCursor] which resolves to a [MouseCursor] based on the current [WidgetState] of the Toggleable. Cupertino Toggleables may not provide a [mouseCursor]. If no [mouseCursor] is provided, [SystemMouseCursors.basic] will be used as the [mouseCursor] across all [WidgetState]s.

This method must be called from the [build] method of the [State] class that uses this mixin. The returned [Widget] must be returned from the build method - potentially after wrapping it in other widgets.

### buildToggleableWithChild

```dart
Widget buildToggleableWithChild({
  FocusNode? focusNode,
  ValueChanged<bool>? onFocusChange,
  bool autofocus = false,
  WidgetStateProperty<MouseCursor>? mouseCursor,
  required Widget child,
})
```

Typically wraps a child that draws the actual visuals of the Toggleable with logic to toggle it.

{@template flutter.widgets.ToggleableStateMixin.buildToggleableWithChild}
If drawing a radial ink reaction is desired (in Material Design for example), consider providing [CustomPaint] with a subclass of [ToggleablePainter] as a [CustomPaint.painter], which implements logic to draw a radial ink reaction for this control. The painter is usually configured with the [ToggleableStateMixin.reaction], [ToggleableStateMixin.position], [ToggleableStateMixin.reactionHoverFade], and [ToggleableStateMixin.reactionFocusFade] animation provided by this mixin. It is expected to draw the visuals of the Toggleable based on the current value of these animations. The animations are triggered by this mixin to transition the Toggleable from one state to another.
{@endtemplate}

Material Toggleables must provide a [mouseCursor] which resolves to a [MouseCursor] based on the current [WidgetState] of the Toggleable. Cupertino Toggleables may not provide a [mouseCursor]. If no [mouseCursor] is provided, [SystemMouseCursors.basic] will be used as the [mouseCursor] across all [WidgetState]s.

This method must be called from the [build] method of the [State] class that uses this mixin. The returned [Widget] must be returned from the build method - potentially after wrapping it in other widgets.

