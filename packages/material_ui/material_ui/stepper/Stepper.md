---
title: Stepper
slug: Stepper-class
---

A material stepper widget that displays progress through a sequence of steps. Steppers are particularly useful in the case of forms where one step requires the completion of another one, or where multiple steps need to be completed in order to submit the whole form.

The widget is a flexible wrapper. A parent class should pass [currentStep] to this widget based on some logic triggered by the three callbacks that it provides.

<callout-box>

An example the shows how to use the [Stepper], and the [Stepper] UI appearance.

{@macro material_ui.dartpad_guide}

{@example /example/lib/stepper/stepper.0.dart#body}

</callout-box>

See also:

- [Step]
- <https://material.io/archive/guidelines/components/steppers.html>

## 构造函数

### new

```dart
const Stepper({
  super.key,
  required List<Step> steps,
  ScrollController? controller,
  ScrollPhysics? physics,
  StepperType type = StepperType.vertical,
  int currentStep = 0,
  ValueChanged<int>? onStepTapped,
  VoidCallback? onStepContinue,
  VoidCallback? onStepCancel,
  ControlsWidgetBuilder? controlsBuilder,
  double? elevation,
  EdgeInsetsGeometry? margin,
  WidgetStateProperty<Color>? connectorColor,
  double? connectorThickness,
  StepIconBuilder? stepIconBuilder,
  double? stepIconHeight,
  double? stepIconWidth,
  EdgeInsets? stepIconMargin,
  Clip clipBehavior = Clip.none,
  EdgeInsetsGeometry? headerPadding,
  EdgeInsetsGeometry? contentPadding,
})
```

Creates a stepper from a list of steps.

This widget is not meant to be rebuilt with a different list of steps unless a key is provided in order to distinguish the old stepper from the new one.

## 实例属性

### clipBehavior

The [Step.content] will be clipped to this Clip type.

Defaults to [Clip.none].

See also:

- [Clip], which explains how to use this property.

### connectorColor

Customize connected lines colors.

Resolves in the following states:

- [WidgetState.selected].
- [WidgetState.disabled].

If not set then the widget will use default colors, primary for selected state and grey.shade400 for disabled state.

### connectorThickness

The thickness of the connecting lines.

### contentPadding

The padding around the content area in both [StepperType.vertical] and [StepperType.horizontal] steppers.

For [StepperType.horizontal], defaults to `EdgeInsets.all(24.0)`.

For [StepperType.vertical], defaults to `EdgeInsetsDirectional.only(start: 60.0, end: 24.0, bottom: 24.0)`. The `start` padding is also increased by the `left` value of [stepIconMargin] if it is provided.

### controller

An object that can be used to control the position to which this scroll view is scrolled.

To control the initial scroll offset of the scroll view, provide a [controller] with its [ScrollController.initialScrollOffset] property set.

### controlsBuilder

The callback for creating custom controls.

If null, the default controls from the current theme will be used.

This callback which takes in a context and a [ControlsDetails] object, which contains step information and two functions: [onStepContinue] and [onStepCancel]. These can be used to control the stepper. For example, reading the [ControlsDetails.currentStep] value within the callback can change the text of the continue or cancel button depending on which step users are at.

<callout-box>

Creates a stepper control with custom buttons.

```dart
Widget build(BuildContext context) {
  return Stepper(
    controlsBuilder:
      (BuildContext context, ControlsDetails details) {
         return Row(
           children: <Widget>[
             TextButton(
               onPressed: details.onStepContinue,
               child: Text('Continue to Step ${details.stepIndex + 1}'),
             ),
             TextButton(
               onPressed: details.onStepCancel,
               child: Text('Back to Step ${details.stepIndex - 1}'),
             ),
           ],
         );
      },
    steps: const <Step>[
      Step(
        title: Text('A'),
        content: SizedBox(
          width: 100.0,
          height: 100.0,
        ),
      ),
      Step(
        title: Text('B'),
        content: SizedBox(
          width: 100.0,
          height: 100.0,
        ),
      ),
    ],
  );
}
```

{@macro material_ui.dartpad_guide}

{@example /example/lib/stepper/stepper.controls_builder.0.dart#body}

</callout-box>

### currentStep

The index into [steps] of the current step whose content is displayed.

### elevation

The elevation of this stepper's [Material] when [type] is [StepperType.horizontal].

### headerPadding

The padding around the header row in both [StepperType.vertical] and [StepperType.horizontal] steppers.

Defaults to `EdgeInsets.symmetric(horizontal: 24.0)`.

### margin

Custom margin on vertical stepper.

### onStepCancel

The callback called when the 'cancel' button is tapped.

If null, the 'cancel' button will be disabled.

### onStepContinue

The callback called when the 'continue' button is tapped.

If null, the 'continue' button will be disabled.

### onStepTapped

The callback called when a step is tapped, with its index passed as an argument.

### physics

How the stepper's scroll view should respond to user input.

For example, determines how the scroll view continues to animate after the user stops dragging the scroll view.

If the stepper is contained within another scrollable it can be helpful to set this property to [ClampingScrollPhysics].

### stepIconBuilder

Callback for creating custom icons for the [steps].

When overriding icon for [StepState.error], please return a widget whose width and height are 14 pixels or less to avoid overflow.

If null, the default icons will be used for respective [StepState].

### stepIconHeight

Overrides the default step icon size height.

### stepIconMargin

Overrides the default step icon margin.

### stepIconWidth

Overrides the default step icon size width.

### steps

The steps of the stepper whose titles, subtitles, icons always get shown.

The length of [steps] must not change.

### type

The type of stepper that determines the layout. In the case of [StepperType.horizontal], the content of the current step is displayed underneath as opposed to the [StepperType.vertical] case where it is displayed in-between.
