---
title: StepStyle
slug: StepStyle-class
---

This class is used to override the default visual properties of [Step] widgets within a [Stepper].

To customize the appearance of a [Step] create an instance of this class with non-null parameters for the step properties whose default value you want to override.

Example usage:

```dart
Step(
  title: const Text('Step 1'),
  content: const Text('Content for Step 1'),
  stepStyle: StepStyle(
    color: Colors.blue,
    errorColor: Colors.red,
    border: Border.all(color: Colors.grey),
    boxShadow: const BoxShadow(blurRadius: 3.0, color: Colors.black26),
    gradient: const LinearGradient(colors: <Color>[Colors.red, Colors.blue]),
    indexStyle: const TextStyle(color: Colors.white),
  ),
)
```

<callout-box>

An example that uses [StepStyle] to customize the appearance of each [Step] in a [Stepper].

{@macro material_ui.dartpad_guide}

{@example /example/lib/stepper/step_style.0.dart#body}

</callout-box>

## 构造函数

### new

```dart
const StepStyle({
  Color? color,
  Color? errorColor,
  Color? connectorColor,
  double? connectorThickness,
  BoxBorder? border,
  BoxShadow? boxShadow,
  Gradient? gradient,
  TextStyle? indexStyle,
})
```

Constructs a [StepStyle].

## 实例属性

### border

Add a border around the step.

Will be applied to the circle in the step.

### boxShadow

Add a shadow around the step.

### color

Overrides the default color of the circle in the step.

### connectorColor

Overrides the default color of the connector line between two steps.

This property only applies when [Stepper.type] is [StepperType.horizontal].

### connectorThickness

Overrides the default thickness of the connector line between two steps.

This property only applies when [Stepper.type] is [StepperType.horizontal].

### errorColor

Overrides the default color of the error indicator in the step.

### gradient

Add a gradient around the step.

If [gradient] is specified, [color] will be ignored.

### indexStyle

Overrides the default style of the index in the step.

## 实例方法

### copyWith

```dart
StepStyle copyWith({
  Color? color,
  Color? errorColor,
  Color? connectorColor,
  double? connectorThickness,
  BoxBorder? border,
  BoxShadow? boxShadow,
  Gradient? gradient,
  TextStyle? indexStyle,
})
```

Returns a copy of this ButtonStyle with the given fields replaced with the new values.

### merge

```dart
StepStyle merge(StepStyle? stepStyle)
```

Returns a copy of this StepStyle where the non-null fields in [stepStyle] have replaced the corresponding null fields in this StepStyle.

In other words, [stepStyle] is used to fill in unspecified (null) fields this StepStyle.
