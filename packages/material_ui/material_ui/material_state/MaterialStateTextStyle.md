---
title: MaterialStateTextStyle
slug: MaterialStateTextStyle-typedef
---

```dart
@Deprecated(
  'Use WidgetStateTextStyle instead. '
  'Moved to the Widgets layer to make code available outside of Material. '
  'This feature was deprecated after v3.19.0-0.3.pre.',
)
typedef MaterialStateTextStyle = WidgetStateTextStyle
```

定义一个同时也是 [MaterialStateProperty] 的 [TextStyle]。

此类的存在是为了让具有 [TextStyle] 类型属性的组件也能接受 [MaterialStateProperty<TextStyle>] 类型的值。Material 状态文本样式属性表示一种取决于组件"交互状态"的文本样式。该状态用一组 [MaterialState]（[Set]）表示，例如 [MaterialState.pressed]、[MaterialState.focused] 和 [MaterialState.hovered]。

[MaterialStateTextStyle] 只应用于文档中明确支持它的组件，例如 [InputDecoration.labelStyle]。

要使用 [MaterialStateTextStyle]，可以选择：1. 创建 [MaterialStateTextStyle] 的子类并实现抽象方法 `resolve`。2. 使用 [MaterialStateTextStyle.resolveWith]，并传入一个用于在给定状态下解析颜色的回调函数。

如果将 [MaterialStateTextStyle] 用于不支持解析 [MaterialStateProperty<TextStyle>] 的属性或参数，那么在所有状态下都会使用其默认颜色值。

要定义一个 `const` 的 [MaterialStateTextStyle]，需要继承 [MaterialStateTextStyle] 并重写其 [resolve] 方法，同时还需要向父类构造函数提供一个 `defaultValue`，以便在编译期就能确定其默认颜色。

另请参阅：

- [WidgetStateTextStyle]，非 Material 版本，可与 `MaterialStateTextStyle` 互换使用。
