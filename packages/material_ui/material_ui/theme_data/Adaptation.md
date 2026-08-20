---
title: Adaptation
slug: Adaptation-class
---

Defines a customized theme for components with an `adaptive` factory constructor.

Currently, only [Switch.adaptive] supports this class.

## 构造函数

### new

```dart
const Adaptation()
```

Creates an [Adaptation].

## 实例属性

### type

no setter
The adaptation's type.

## 实例方法

### adapt

```dart
T adapt(ThemeData theme, T defaultValue)
```

Typically, this is overridden to return an instance of a custom component ThemeData class, like [SwitchThemeData], instead of the defaultValue.

Factory constructors that support adaptations - currently only [Switch.adaptive] - look for a type-specific adaptation in [ThemeData.adaptationMap] when computing their effective default component theme. If a matching adaptation is not found, the component may choose to use a default adaptation. For example, the [Switch.adaptive] component uses an empty [SwitchThemeData] if a matching adaptation is not found, for the sake of backwards compatibility.

<callout-box>

This sample shows how to create and use subclasses of [Adaptation] that define adaptive [SwitchThemeData]s. The [adapt] method in this example is overridden to only customize cupertino-style switches, but it can also be used to customize any other platforms.

{@macro material_ui.dartpad_guide}

{@example /example/lib/switch/switch.4.dart#body}

</callout-box>
