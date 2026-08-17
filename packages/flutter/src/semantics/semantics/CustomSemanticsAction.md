---
title: CustomSemanticsAction
slug: CustomSemanticsAction-class
---

自定义语义操作的标识符。

可以提供自定义语义操作，使复杂的用户交互更易于无障碍访问。例如，如果应用有一个拖放列表，需要用户按住某项才能移动它，那么使用硬件开关与应用交互的用户可能会遇到困难。此时可以创建自定义操作，并将其与在列表中上移或下移某项的处理器配对，从而实现无障碍访问。

在 Android 上，这些操作会显示在本地上下文菜单中；在 iOS 上，则会显示在径向上下文菜单中。

本地化和文本方向不会自动应用于所提供的 label 或 hint。

此类的实例应使用 const 创建，或将新实例缓存在静态字段中。

另请参阅：

- [SemanticsProperties]，可在其中提供自定义操作的处理器。

## 构造函数

### new

```dart
const CustomSemanticsAction({required String? label})
```

创建一个新的 [CustomSemanticsAction]。

[label] 不得为空。

### overridingAction

```dart
const CustomSemanticsAction.overridingAction({
  required String? hint,
  required SemanticsAction? action,
})
```

创建一个覆盖标准语义操作的新 [CustomSemanticsAction]。

[hint] 不得为空。

## 静态方法

### getAction

```dart
CustomSemanticsAction? getAction(int id)
```

获取给定标识符对应的 `action`。

### getIdentifier

```dart
int getIdentifier(CustomSemanticsAction action)
```

获取给定 `action` 对应的标识符。

### resetForTests

```dart
void resetForTests()
```

在测试之间重置内部状态。如果断言被禁用，则不执行任何操作。

## 实例属性

### action

此操作所替代的标准语义操作。

### hint

此自定义语义操作的提示描述。

### label

此自定义语义操作的用户可读名称。
