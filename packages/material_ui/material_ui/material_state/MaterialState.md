---
title: MaterialState
slug: MaterialState-typedef
---

```dart
@Deprecated(
  'Use WidgetState instead. '
  'Moved to the Widgets layer to make code available outside of Material. '
  'This feature was deprecated after v3.19.0-0.3.pre.',
)
typedef MaterialState = WidgetState
```

部分 Material 组件在接收用户输入时可能进入的交互状态。

这些状态的定义参见 https://material.io/design/interaction/states.html#usage 。

一些 Material 组件会用 `Set<MaterialState>` 跟踪其当前状态。

另请参阅：

- [WidgetState]，一个通用的非 Material 版本，可与 `MaterialState` 互换使用。两者功能上相同，区别在于 [WidgetState] 可以在 Material 之外使用。
- [MaterialStateProperty]，一个接口，供那些会根据组件的 material 状态"解析"出不同值的对象实现。
  {@template material_ui.MaterialStateProperty.implementations}
- [MaterialStateColor]，一个同时实现了 `MaterialStateProperty` 的 [Color]，用于需要接受 [Color] 或 `MaterialStateProperty<Color>` 的 API。
- [MaterialStateMouseCursor]，一个同时实现了 `MaterialStateProperty` 的 [MouseCursor]，用于需要接受 [MouseCursor] 或 [MaterialStateProperty<MouseCursor>] 的 API。
- [MaterialStateOutlinedBorder]，一个同时实现了 `MaterialStateProperty` 的 [OutlinedBorder]，用于需要接受 [OutlinedBorder] 或 [MaterialStateProperty<OutlinedBorder>] 的 API。
- [MaterialStateOutlineInputBorder]，一个同时实现了 `MaterialStateProperty` 的 [OutlineInputBorder]，用于需要接受 [OutlineInputBorder] 或 [MaterialStateProperty<OutlineInputBorder>] 的 API。
- [MaterialStateUnderlineInputBorder]，一个同时实现了 `MaterialStateProperty` 的 [UnderlineInputBorder]，用于需要接受 [UnderlineInputBorder] 或 [MaterialStateProperty<UnderlineInputBorder>] 的 API。
- [MaterialStateBorderSide]，一个同时实现了 `MaterialStateProperty` 的 [BorderSide]，用于需要接受 [BorderSide] 或 [MaterialStateProperty<BorderSide>] 的 API。
- [MaterialStateTextStyle]，一个同时实现了 `MaterialStateProperty` 的 [TextStyle]，用于需要接受 [TextStyle] 或 [MaterialStateProperty<TextStyle>] 的 API。
  {@endtemplate}
