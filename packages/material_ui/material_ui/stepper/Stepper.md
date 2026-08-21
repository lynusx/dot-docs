---
title: Stepper
slug: Stepper-class
---

用于展示一系列步骤进度的 Material 风格步骤条组件。步骤条尤其适用于某一步骤需要先完成另一步骤才能进行、或需要完成多个步骤才能提交整个表单的场景。

该组件是一个灵活的包装器。父级类应根据其提供的三个回调所触发的某些逻辑，把 [currentStep] 传给这个组件。

<callout-box>

一个展示如何使用 [Stepper] 及其 UI 外观的示例。

{@macro material_ui.dartpad_guide}

{@example /example/lib/stepper/stepper.0.dart#body}

</callout-box>

另请参阅：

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

根据步骤列表创建一个步骤条。

除非提供了 key 用以区分新旧步骤条，否则不应使用不同的步骤列表重建该组件。

## 实例属性

### clipBehavior

[Step.content] 会按照这个 Clip 类型进行裁剪。

默认为 [Clip.none]。

另请参阅：

- [Clip]，其中说明了该属性的用法。

### connectorColor

自定义连接线的颜色。

会在以下状态下解析：

- [WidgetState.selected]。
- [WidgetState.disabled]。

如果未设置，该组件将使用默认颜色：选中状态使用主色，禁用状态使用 grey.shade400。

### connectorThickness

连接线的粗细。

### contentPadding

[StepperType.vertical] 和 [StepperType.horizontal] 两种步骤条中内容区域周围的内边距。

对于 [StepperType.horizontal]，默认值为 `EdgeInsets.all(24.0)`。

对于 [StepperType.vertical]，默认值为 `EdgeInsetsDirectional.only(start: 60.0, end: 24.0, bottom: 24.0)`。如果提供了 [stepIconMargin]，其 `left` 值还会额外增加到 `start` 内边距上。

### controller

用于控制该滚动视图滚动位置的对象。

要控制滚动视图的初始滚动偏移量，可提供一个设置了 [ScrollController.initialScrollOffset] 属性的 [controller]。

### controlsBuilder

用于创建自定义控制按钮的回调。

如果为 null，将使用当前主题提供的默认控制按钮。

该回调接受一个 context 和一个 [ControlsDetails] 对象，后者包含步骤信息以及两个函数：[onStepContinue] 和 [onStepCancel]，可用来控制步骤条。例如，在回调中读取 [ControlsDetails.currentStep] 的值，可以根据用户所在的步骤更改“继续”或“取消”按钮的文本。

<callout-box>

创建一个带自定义按钮的步骤条控制区域。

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

当前显示其内容的步骤在 [steps] 中的索引。

### elevation

当 [type] 为 [StepperType.horizontal] 时，该步骤条所用 [Material] 的阴影高度。

### headerPadding

[StepperType.vertical] 和 [StepperType.horizontal] 两种步骤条中标题行周围的内边距。

默认值为 `EdgeInsets.symmetric(horizontal: 24.0)`。

### margin

垂直步骤条上的自定义外边距。

### onStepCancel

点击“取消”按钮时调用的回调。

如果为 null，“取消”按钮将被禁用。

### onStepContinue

点击“继续”按钮时调用的回调。

如果为 null，“继续”按钮将被禁用。

### onStepTapped

点击某个步骤时调用的回调，会把该步骤的索引作为参数传入。

### physics

该步骤条的滚动视图应如何响应用户输入。

例如，决定用户停止拖动滚动视图后，该滚动视图如何继续动画。

如果该步骤条包含在另一个可滚动组件内，把这个属性设为 [ClampingScrollPhysics] 会有帮助。

### stepIconBuilder

用于为 [steps] 创建自定义图标的回调。

为 [StepState.error] 覆盖图标时，请返回宽度和高度都不超过 14 像素的组件，以避免溢出。

如果为 null，将为各个 [StepState] 使用默认图标。

### stepIconHeight

覆盖步骤图标的默认高度。

### stepIconMargin

覆盖步骤图标的默认外边距。

### stepIconWidth

覆盖步骤图标的默认宽度。

### steps

该步骤条的步骤列表，其标题、副标题、图标始终会显示。

[steps] 的长度不能改变。

### type

决定步骤条布局的类型。对于 [StepperType.horizontal]，当前步骤的内容显示在下方；而对于 [StepperType.vertical]，内容则显示在步骤之间。
