---
title: SystemColor
slug: SystemColor-class
---

在操作系统 UI 调色板中指定的一种颜色。

截至当前版本，系统颜色仅在 Web 上受支持。要检查当前平台是否支持系统颜色，可使用静态字段 [platformProvidesSystemColors]。如果该字段为 `false`，此类中的其他函数会抛出 [UnsupportedError]。

此类通常与 [AccessibilityFeatures.highContrast] 结合使用。特别是在 Windows 上，当用户启用高对比度模式时，可能还会选择应用用户界面应使用的特定颜色。虽然应用通常会使用自定义的颜色主题和设计语言，但在高对比度模式下，建议组件使用系统指定的颜色，以提升用户的内容可读性。

"浅色"系统颜色可通过 [SystemColor.light] 获取，"深色"系统颜色可通过 [SystemColor.dark] 获取。

示例：

```dart
import 'dart:ui';

Color getSystemAccentColor() {
  Color? systemAccentColor;
  if (SystemColor.platformProvidesSystemColors) {
    if (PlatformDispatcher.instance.platformBrightness == Brightness.light) {
      systemAccentColor = SystemColor.light.accentColor.value;
    } else {
      systemAccentColor = SystemColor.dark.accentColor.value;
    }
  }

  return systemAccentColor ?? const Color(0xFF007AFF);
}
```

另请参阅：

- https://drafts.csswg.org/css-color/#css-system-colors
- https://developer.mozilla.org/en-US/docs/Web/CSS/system-color
- https://developer.mozilla.org/en-US/docs/Web/CSS/@media/forced-colors

## 构造函数

### new

```dart
const SystemColor({required String name, Color? value})
```

创建一个系统颜色的实例。

[name] 是该颜色的名称。由 [SystemColorPalette] 提供的系统颜色，如 [SystemColorPalette.accentColor] 和 [SystemColorPalette.buttonText]，使用 [W3C CSS 规范](https://drafts.csswg.org/css-color/#css-system-colors)中定义的标准名称。

[value] 是该颜色的取值，如果支持此颜色名称则有值，不支持则为空。

## 静态属性

### dark

深色模式下的系统颜色调色板。

### light

浅色模式下的系统颜色调色板。

### platformProvidesSystemColors

无设置器（no setter）
如果当前平台提供系统颜色，返回 `true`。

截至当前版本，系统颜色仅在 Web 上受支持。

另请参阅：

- [isSupported]，返回某个特定颜色是否受支持。

## 实例属性

### isSupported

无设置器（no setter）
如果当前平台提供名称为给定 [name] 的系统颜色，返回 `true`。

另请参阅：

- [platformProvidesSystemColors]，返回当前平台是否提供系统颜色。

### name

标准系统颜色名称，由 W3C CSS 规范定义。

Flutter 中的系统颜色名称区分大小写，这样便于将颜色名称用作 [Map] 的键。这与 CSS 不同——在 CSS 中系统颜色名称不区分大小写，也就是说，指定 `background-color: aCcEnTcOlOr` 等价于指定 `background-color: AccentColor`。

另请参阅：

- https://drafts.csswg.org/css-color/#css-system-colors

### value

名称为 [name] 的颜色所使用的颜色取值，如果支持的话。

如果 [isSupported] 为 `false`，[value] 为空；如果 [isSupported] 为 `true`，[value] 不为空。
