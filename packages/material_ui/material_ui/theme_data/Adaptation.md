---
title: Adaptation
slug: Adaptation-class
---

为带有 `adaptive` 工厂构造函数的组件定义一个自定义主题。

目前只有 [Switch.adaptive] 支持此类。

## 构造函数

### new

```dart
const Adaptation()
```

创建一个 [Adaptation]。

## 实例属性

### type

无 setter
此适配（adaptation）的类型。

## 实例方法

### adapt

```dart
T adapt(ThemeData theme, T defaultValue)
```

通常会重写此方法，使其返回一个自定义组件 ThemeData 类的实例（例如 [SwitchThemeData]），而不是返回 defaultValue。

支持适配（adaptation）的工厂构造函数——目前只有 [Switch.adaptive]——在计算其有效的默认组件主题时，会在 [ThemeData.adaptationMap] 中查找特定类型的适配。如果没有找到匹配的适配，组件可以选择使用默认适配。例如，出于向后兼容的考虑，[Switch.adaptive] 组件在找不到匹配适配时会使用一个空的 [SwitchThemeData]。

<callout-box>

此示例展示了如何创建并使用定义了自适应 [SwitchThemeData] 的 [Adaptation] 子类。示例中重写的 [adapt] 方法只会自定义 Cupertino 风格的开关，但它同样可以用于自定义其他任何平台。

{@macro material_ui.dartpad_guide}

{@example /example/lib/switch/switch.4.dart#body}

</callout-box>
