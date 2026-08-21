---
title: MaterialStateColor
slug: MaterialStateColor-typedef
---

```dart
@Deprecated(
  'Use WidgetStateColor instead. '
  'Moved to the Widgets layer to make code available outside of Material. '
  'This feature was deprecated after v3.19.0-0.3.pre.',
)
typedef MaterialStateColor = WidgetStateColor
```

定义一个同时也是 [MaterialStateProperty] 的 [Color]。

此类的存在是为了让具有 [Color] 类型属性的组件也能接受 [MaterialStateProperty<Color>] 类型的值。material 状态颜色属性表示一种取决于组件"交互状态"的颜色。此状态用一个 [MaterialState] 的 [Set] 表示，例如 [MaterialState.pressed]、[MaterialState.focused] 和 [MaterialState.hovered]。

[MaterialStateColor] 只能用于文档中明确说明支持它的组件，例如 [TimePickerThemeData.dayPeriodColor]。

要使用 [MaterialStateColor]，可以选择以下两种方式之一：1. 创建 [MaterialStateColor] 的子类，并实现抽象方法 `resolve`。2. 使用 [MaterialStateColor.resolveWith]，并传入一个用于在给定状态下解析颜色的回调函数。

如果将 [MaterialStateColor] 用于不支持解析 [MaterialStateProperty<Color>] 的属性或参数，则其默认颜色值会用于所有状态。

要定义一个 `const` 的 [MaterialStateColor]，需要继承 [MaterialStateColor] 并重写其 [resolve] 方法。还需要向父类构造函数提供一个 `defaultValue`，以便在编译期就能确定其默认颜色。

<callout-box>

此示例定义了一个带有 const 构造函数的 [MaterialStateColor]。

```dart
// ignore: deprecated_member_use
class MyColor extends MaterialStateColor {
  const MyColor() : super(_defaultColor);

  static const int _defaultColor = 0xcafefeed;
  static const int _pressedColor = 0xdeadbeef;

  @override
  // ignore: deprecated_member_use
  Color resolve(Set<MaterialState> states) {
    // ignore: deprecated_member_use
    if (states.contains(MaterialState.pressed)) {
      return const Color(_pressedColor);
    }
    return const Color(_defaultColor);
  }
}
```

</callout-box>

另请参阅

- [WidgetStateColor]，非 Material 版本，可与 `MaterialStateColor` 互换使用。
