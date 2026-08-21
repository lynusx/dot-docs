---
title: VisualDensity
slug: VisualDensity-class
---

定义用户界面组件的视觉密度。

在界面语境中，密度指的是界面组件在垂直和水平方向上的"紧凑程度"。它是无量纲的，因为对不同的界面组件来说其含义各不相同。

垂直和水平密度的默认值均为零，对应 Material Design 规范中组件的默认视觉密度。它不影响文本大小、图标大小或内边距取值。

默认视觉密度因平台而异：移动平台（Android、iOS、Fuchsia）使用 [VisualDensity.standard]，桌面平台（macOS、Windows、Linux）使用 [VisualDensity.compact]。详见 [defaultDensityForPlatform]。

例如，对于按钮，它影响按钮子组件周围的间距；对于列表，它影响列表条目基线之间的距离；对于纸片（chip），它只影响垂直尺寸，不影响水平尺寸。

以下是一些会响应密度变化的组件示例：

- [Checkbox]
- [Chip]
- [ElevatedButton]
- [FilledButton]
- [IconButton]
- [InputDecorator]（为 [TextField] 等提供密度支持）
- [ListTile]
- [MaterialButton]
- [OutlinedButton]
- [Radio]
- [RawMaterialButton]
- [TextButton]

另请参阅：

- [ThemeData.visualDensity]，此属性用于指定 Material 组件的基础水平密度。
- [Material Design 关于密度的指南](https://material.io/design/layout/applying-density.html)。

## 构造函数

### new

```dart
const VisualDensity({double horizontal = 0.0, double vertical = 0.0})
```

[VisualDensity] 的 const 构造函数。

[horizontal] 和 [vertical] 参数必须在 [minimumDensity] 和 [maximumDensity] 之间（含两端）。

## 静态属性

### adaptivePlatformDensity

无设置器
根据 [defaultTargetPlatform] 所指示的框架当前运行平台，返回一个自适应的 [VisualDensity]。

当 [defaultTargetPlatform] 为桌面平台时，返回 [compact]；对于其他平台，返回一个默认构造的 [VisualDensity]。

另请参阅：

- [defaultDensityForPlatform]，根据给定的平台返回一个自适应的 [VisualDensity]。
- [defaultTargetPlatform]，返回框架当前运行所在的平台。

### comfortable

[VisualDensity] 的"舒适（comfortable）"档位。

各组件会独立解读密度取值，根据 Material Design 规范中针对其具体用例的"舒适"设置，使自身在视觉上比 [standard] 更密集、比 [compact] 更松散，程度各不相同。

它对应两轴均为 -1 的密度值。

### compact

[VisualDensity] 的"紧凑（compact）"档位。

各组件会独立解读密度取值，根据 Material Design 规范中针对其具体用例的"舒适"设置，使自身在视觉上比 [standard] 和 [comfortable] 更密集，程度各不相同。

它对应两轴均为 -2 的密度值。

### maximumDensity

允许的最大密度。

### minimumDensity

允许的最小密度。

### standard

[ThemeData] 中 [VisualDensity] 的默认档位。

此默认值表示的视觉密度比 [comfortable] 或 [compact] 都更松散，对应两轴均为零的密度值。

## 静态方法

### defaultDensityForPlatform

```dart
VisualDensity defaultDensityForPlatform(TargetPlatform platform)
```

根据给定的 [platform] 返回一个自适应的 [VisualDensity]。

对于移动平台（Android、iOS、Fuchsia），返回 [VisualDensity.standard]；对于桌面平台（macOS、Windows、Linux），返回 [VisualDensity.compact]。

另请参阅：

- [adaptivePlatformDensity]，根据 [defaultTargetPlatform] 返回一个自适应的 [VisualDensity]。

### lerp

```dart
VisualDensity lerp(VisualDensity a, VisualDensity b, double t)
```

在两个密度值之间做线性插值。

## 实例属性

### baseSizeAdjustment

无设置器
界面组件视觉密度以逻辑像素表示的基础调整量。

输入的密度取值会乘以一个常数，从而得到符合 Material Design 指南的基础尺寸调整量。

各组件可能会根据自身对密度的独立解读来调整此值。

### horizontal

界面组件的水平视觉密度。

此属性只影响组件之间以及组件内部的水平间距，以支持不同的界面视觉密度。它不影响文本大小、图标大小或内边距取值。默认值为 0.0，对应 Material Design 规范中指定的度量标准。取值范围可以是 [minimumDensity] 到 [maximumDensity]（含两端）。

另请参阅：

- [ThemeData.visualDensity]，此属性用于指定 Material 组件的基础水平密度。
- [Material Design 关于密度的指南](https://material.io/design/layout/applying-density.html)。

### vertical

界面组件的垂直视觉密度。

此属性只影响组件之间以及组件内部的垂直间距，以支持不同的界面视觉密度。它不影响文本大小、图标大小或内边距取值。默认值为 0.0，对应 Material Design 规范中指定的度量标准。取值范围可以是 [minimumDensity] 到 [maximumDensity]（含两端）。

另请参阅：

- [ThemeData.visualDensity]，此属性用于指定 Material 组件的基础垂直密度。
- [Material Design 关于密度的指南](https://material.io/design/layout/applying-density.html)。

## 实例方法

### copyWith

```dart
VisualDensity copyWith({double? horizontal, double? vertical})
```

复制当前的 [VisualDensity]，并用给定的取值替换当前的取值。

### effectiveConstraints

```dart
BoxConstraints effectiveConstraints(BoxConstraints constraints)
```

返回 [constraints] 的一份副本，其最小宽度和最小高度已根据 [baseSizeAdjustment] 更新。

生成的 minWidth 和 minHeight 取值会分别被钳制为不超过 maxWidth 和 maxHeight。
