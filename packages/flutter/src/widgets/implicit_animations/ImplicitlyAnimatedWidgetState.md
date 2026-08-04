---
title: ImplicitlyAnimatedWidgetState
slug: ImplicitlyAnimatedWidgetState-class
---

A base class for the `State` of widgets with implicit animations.

[ImplicitlyAnimatedWidgetState] requires that subclasses respond to the animation themselves. If you would like `setState()` to be called automatically as the animation changes, use [AnimatedWidgetBaseState].

Properties that subclasses choose to animate are represented by [Tween] instances. Subclasses must implement the [forEachTween] method to allow [ImplicitlyAnimatedWidgetState] to iterate through the widget's fields and animate them.

## 实例属性

### animation
no setter
The animation driving this widget's implicit animations.

### controller
The animation controller driving this widget's implicit animations.

## 实例方法

### didUpdateTweens

```dart
void didUpdateTweens()
```

Optional hook for subclasses that runs after all tweens have been updated via [forEachTween].

Any properties that depend upon tweens created by [forEachTween] should be updated within [didUpdateTweens], not within [forEachTween].

This method will be called both:

1. After the tweens are _initially_ constructed (by the `constructor` argument to the [TweenVisitor] that's passed to [forEachTween]). In this case, the tweens are likely to contain only a [Tween.begin] value and not a [Tween.end].

2. When the state's [widget] is updated, and one or more of the tweens visited by [forEachTween] specifies a target value that's different than the widget's current value, thus signaling that the [animation] should run. In this case, the [Tween.begin] value for each tween will an evaluation of the tween against the current [animation], and the [Tween.end] value for each tween will be the target value.

### forEachTween

```dart
void forEachTween(TweenVisitor<dynamic> visitor)
```

Visits each tween controlled by this state with the specified `visitor` function.

### Subclass responsibility

Properties to be animated are represented by [Tween] member variables in the state. For each such tween, [forEachTween] implementations are expected to call `visitor` with the appropriate arguments and store the result back into the member variable. The arguments to `visitor` are as follows:

{@macro flutter.widgets.TweenVisitor.arguments}

### When this method will be called

[forEachTween] is initially called during [initState]. It is expected that the visitor's `tween` argument will be set to null, causing the visitor to call its `constructor` argument to construct the tween for the first time. The resulting tween will have its `begin` value set to the target value and will have its `end` value set to null. The animation will not be started.

When this state's [widget] is updated (thus triggering the [didUpdateWidget] method to be called), [forEachTween] will be called again to check if the target value has changed. If the target value has changed, signaling that the [animation] should start, then the visitor will update the tween's `start` and `end` values accordingly, and the animation will be started.

### Other member variables

Subclasses that contain properties based on tweens created by [forEachTween] should override [didUpdateTweens] to update those properties. Dependent properties should not be updated within [forEachTween].

{@tool snippet}

This sample implements an implicitly animated widget's `State`. The widget animates between colors whenever `widget.targetColor` changes.

```dart
class MyWidgetState extends AnimatedWidgetBaseState<MyWidget> {
  ColorTween? _colorTween;

  @override
  Widget build(BuildContext context) {
    return Text(
      'Hello World',
      // Computes the value of the text color at any given time.
      style: TextStyle(color: _colorTween?.evaluate(animation)),
    );
  }

  @override
  void forEachTween(TweenVisitor<dynamic> visitor) {
    // Update the tween using the provided visitor function.
    _colorTween = visitor(
      // The latest tween value. Can be `null`.
      _colorTween,
      // The color value toward which we are animating.
      widget.targetColor,
      // A function that takes a color value and returns a tween
      // beginning at that value.
      (dynamic value) => ColorTween(begin: value as Color?),
    ) as ColorTween?;

    // We could have more tweens than one by using the visitor
    // multiple times.
  }
}
```
{@end-tool}

