---
title: Step
slug: Step-class
---

A material step used in [Stepper]. The step can have a title and subtitle, an icon within its circle, some content and a state that governs its styling.

See also:

- [Stepper]
- <https://material.io/archive/guidelines/components/steppers.html>

## 构造函数

### new

```dart
const Step({
  required Widget title,
  Widget? subtitle,
  required Widget content,
  StepState state = StepState.indexed,
  bool isActive = false,
  Widget? label,
  StepStyle? stepStyle,
})
```

Creates a step for a [Stepper].

## 实例属性

### content

The content of the step that appears below the [title] and [subtitle].

Below the content, every step has a 'continue' and 'cancel' button.

### isActive

Whether or not the step is active. The flag only influences styling.

### label

Only [StepperType.horizontal], Optional widget that appears under the [title]. By default, uses the `bodyLarge` theme.

### state

The state of the step which determines the styling of its components and whether steps are interactive.

### stepStyle

Optional overrides for the step's default visual configuration.

### subtitle

The subtitle of the step that appears below the title and has a smaller font size. It typically gives more details that complement the title.

If null, the subtitle is not shown.

### title

The title of the step that typically describes it.
