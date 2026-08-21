---
title: AnimatedTheme
slug: AnimatedTheme-class
---

[Theme] 的动画版本，每当给定主题发生变化时，会在指定时长内自动过渡颜色等属性。

下面展示了使用此组件（并将 [curve] 设置为 [Curves.elasticInOut]）时的效果。
{@animation 250 266 https://flutter.github.io/assets-for-api-docs/assets/widgets/animated_theme.mp4}

另请参阅：

- [Theme]，[AnimatedTheme] 借助它来实际应用插值后的主题。
- [ThemeData]，描述了主题的实际配置。
- [MaterialApp]，包含一个通过 [MaterialApp.theme] 参数配置的 [AnimatedTheme] 组件。

## 构造函数

### new

```dart
const AnimatedTheme({
  super.key,
  required ThemeData data,
  super.curve,
  super.duration = kThemeAnimationDuration,
  super.onEnd,
  required Widget child,
})
```

创建一个动画主题。

默认情况下，主题过渡使用线性曲线。

## 实例属性

### child

组件树中位于此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### data

为后代组件指定颜色和排版取值。
