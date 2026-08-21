---
title: ControlsDetails
slug: ControlsDetails-class
---

用于容纳构建 Stepper 组件中某一步骤的“继续”和“取消”控制按钮所需全部信息的容器。

由 [Stepper.controlsBuilder] 使用。

## 构造函数

### new

```dart
const ControlsDetails({
  required int currentStep,
  required int stepIndex,
  VoidCallback? onStepCancel,
  VoidCallback? onStepContinue,
})
```

创建一组描述 Stepper 状态的详情信息。

## 实例属性

### currentStep

外层 [Stepper] 组件当前激活的索引。如果用户刚切换了步骤，动画正过渡到该步骤，这个值可能与 [stepIndex] 不同。

### isActive

无 setter。
表示所指步骤是否也是当前激活的步骤。如果用户刚触发了切换到新步骤的过渡动画，某些 [Stepper.type] 取值会导致新旧两个步骤在动画过渡期间同时被渲染。

### onStepCancel

点击“取消”按钮时调用的回调。

如果为 null，“取消”按钮将被禁用。

### onStepContinue

点击“继续”按钮时调用的回调。

如果为 null，“继续”按钮将被禁用。

### stepIndex

正在为其构建控制按钮的步骤索引。如果用户刚切换了步骤，而该步骤正在向外过渡，这个值不一定是当前激活的索引。要判断某个构建器是在为当前激活的步骤构建，还是在为正被移出的步骤构建，请参见 [isActive]。
