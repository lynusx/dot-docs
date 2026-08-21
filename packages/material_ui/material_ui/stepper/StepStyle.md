---
title: StepStyle
slug: StepStyle-class
---

这个类用于覆盖 [Stepper] 中 [Step] 组件的默认视觉属性。

要自定义 [Step] 的外观，创建该类的实例，并为想要覆盖默认值的步骤属性传入非 null 参数。

用法示例：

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

一个使用 [StepStyle] 自定义 [Stepper] 中每个 [Step] 外观的示例。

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

构造一个 [StepStyle]。

## 实例属性

### border

为步骤添加边框。

会应用到步骤中的圆圈上。

### boxShadow

为步骤添加阴影。

### color

覆盖步骤中圆圈的默认颜色。

### connectorColor

覆盖两个步骤之间连接线的默认颜色。

该属性仅在 [Stepper.type] 为 [StepperType.horizontal] 时生效。

### connectorThickness

覆盖两个步骤之间连接线的默认粗细。

该属性仅在 [Stepper.type] 为 [StepperType.horizontal] 时生效。

### errorColor

覆盖步骤中错误指示器的默认颜色。

### gradient

为步骤添加渐变。

如果指定了 [gradient]，[color] 将被忽略。

### indexStyle

覆盖步骤中索引的默认样式。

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

返回一份该 ButtonStyle 的副本，其中指定字段被替换为新值。

### merge

```dart
StepStyle merge(StepStyle? stepStyle)
```

返回一份该 StepStyle 的副本，其中 [stepStyle] 里的非 null 字段会替换该 StepStyle 中对应的 null 字段。

换句话说，[stepStyle] 用于填充该 StepStyle 中未指定（null）的字段。
