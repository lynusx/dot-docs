---
title: InspectorButton
slug: InspectorButton-class
---

用于创建 Material 或 Cupertino 风格检查器按钮的抽象基类。

子类需负责在 [build] 方法中实现特定设计风格的渲染逻辑，并通过 [foregroundColor] 和 [backgroundColor] 提供特定设计风格的颜色。

## 构造函数

### new

```dart
const InspectorButton({
  Key? key,
  required VoidCallback onPressed,
  required String semanticsLabel,
  required IconData icon,
  GlobalKey? buttonKey,
  required InspectorButtonVariant variant,
  bool? toggledOn,
})
```

创建一个检查器按钮。

这是各命名构造函数所使用的基础构造函数。

### filled

```dart
const InspectorButton.filled({
  Key? key,
  required VoidCallback onPressed,
  required String semanticsLabel,
  required IconData icon,
  GlobalKey? buttonKey,
})
```

创建一个采用 [InspectorButtonVariant.filled] 样式的检查器按钮。

该按钮通常具有纯色背景和一个形成对比的图标。

### iconOnly

```dart
const InspectorButton.iconOnly({
  Key? key,
  required VoidCallback onPressed,
  required String semanticsLabel,
  required IconData icon,
})
```

创建一个采用 [InspectorButtonVariant.iconOnly] 样式的检查器按钮。

该按钮通常只显示一个图标，并带有透明背景。

### toggle

```dart
const InspectorButton.toggle({
  Key? key,
  required VoidCallback onPressed,
  required String semanticsLabel,
  required IconData icon,
  bool? toggledOn = true,
})
```

创建一个采用 [InspectorButtonVariant.toggle] 样式的检查器按钮。

该按钮可以处于“开”或“关”状态，并以视觉方式呈现。[toggledOn] 参数默认为 `true`。

## 静态属性

### buttonIconSize

当图标不是唯一元素时（例如在 filled 或 toggle 按钮中）图标的标准大小。

对于 [InspectorButtonVariant.iconOnly]，图标通常会占满整个 [buttonSize]。

### buttonSize

按钮的标准高度和宽度。

## 实例属性

### buttonKey

用于标识该按钮组件的可选 key。

### icon

按钮内要显示的图标。

### iconSizeForVariant

无 setter
根据按钮的 [variant] 获取适当的图标大小。

如果 variant 是 [InspectorButtonVariant.iconOnly]，则返回 [buttonSize]，否则返回 [buttonIconSize]。

### onPressed

点击该按钮时调用的回调。

### semanticsLabel

该按钮的语义标签，用于无障碍访问。

### toggledOn

对于 [InspectorButtonVariant.toggle] 按钮，该属性决定按钮当前处于“开”（true）还是“关”（false）状态。

### variant

该按钮在视觉和行为上的变体。

可用样式请参阅 [InspectorButtonVariant]。

## 实例方法

### backgroundColor

```dart
Color backgroundColor(BuildContext context)
```

为该按钮提供适当的背景颜色。

### foregroundColor

```dart
Color foregroundColor(BuildContext context)
```

为该按钮图标提供适当的前景颜色。
