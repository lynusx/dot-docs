---
title: Step
slug: Step-class
---

在 [Stepper] 中使用的 Material 风格步骤。该步骤可以有标题和副标题、圆圈内的图标、一些内容，以及一个决定其样式的状态。

另请参阅：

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

为 [Stepper] 创建一个步骤。

## 实例属性

### content

显示在 [title] 和 [subtitle] 下方的步骤内容。

内容下方，每个步骤都有一个“继续”按钮和一个“取消”按钮。

### isActive

该步骤是否处于激活状态。这个标志只影响样式。

### label

仅在 [StepperType.horizontal] 下使用，显示在 [title] 下方的可选组件。默认使用 `bodyLarge` 主题样式。

### state

该步骤的状态，决定其各组成部分的样式，以及步骤是否可交互。

### stepStyle

对该步骤默认视觉配置的可选覆盖项。

### subtitle

显示在标题下方、字号较小的步骤副标题，通常用来补充说明标题。

如果为 null，则不显示副标题。

### title

步骤的标题，通常用于描述该步骤。
